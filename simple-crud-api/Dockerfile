FROM eclipse-temurin:8-jdk
WORKDIR /app
COPY . .
RUN chmod +x gradlew && ./gradlew clean build -x test
EXPOSE 8080
CMD ["sh", "-c", "java -jar build/libs/*.jar"]
