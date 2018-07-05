Qualified path for EmployeeRepository interface

/spring-boot-rest-service-h2/src/main/java/com/springboot/rest/h2/springbootrestserviceh2/repository/EmployeeRepository.java

We create a simple interface EmployeeRepository extending JpaRepository.

		@Repository
		public interface EmployeeRepository extends JpaRepository<Employee, Integer>{

Notes:
We are extending JpaRepository using two generics - Employee & Integer. Employee is the entity that is being managed and the primary key of Employee is Integer.
JpaRepository (Defined in Spring Data JPA) is the JPA specific Repository interface.

JpaRepository:

		public interface JpaRepository<T, ID extends Serializable>
				extends PagingAndSortingRepository<T, ID>, QueryByExampleExecutor<T> {

JpaRepository extends PagingAndSortingRepository which in turn extends CrudRepository interface. So, JpaRepository inherits all the methods from the two interfaces shown below.

PagingAndSortingRepository:

		public abstract interface PagingAndSortingRepository extends CrudRepository {
		  
		  public abstract Iterable findAll(Sort arg0);
		  
		  public abstract Page findAll(Pageable arg0);

		}

CrudRepository:

		public interface CrudRepository<T, ID extends Serializable>
			extends Repository<T, ID> {

			<S extends T> S save(S entity);

			T findOne(ID primaryKey);       

			Iterable<T> findAll();          

			Integer count();                   

			void delete(T entity);          

			boolean exists(ID primaryKey);  

			// … more functionality omitted.
		}