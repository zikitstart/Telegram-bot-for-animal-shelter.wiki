# Client Controller
## createClient
Создаёт нового клиента (Потенциального усыновителя) в базе данных
> HTTP method - POST/client
## updateClient
Обновляет данные о существующем клиенте (Потенциальный усыновитель) в базе данных
> HTTP method - PUT/client
## getClientByChatIdAndPetType
Возвращает клиента (Потенциального усыновителя) по заданным параметрам из базы данных
> HTTP method - GET/client/chatId-petType
## getClientByChatId
Возвращает клиента (Потенциального усыновителя) по заданному идентификатору из базы данных
> HTTP method - GET/client/chatId
## deleteClient
Удаляет информацию о клиенте (Потенциальный усыновитель) из базы данных по заданному идентификатору
> HTTP method - DELETE/client/{id}

# Client Details Controller
## createClientDetails
Создаёт нового усыновителя в базе данных
> HTTP method - POST/client-details
## updateClientDetails
Обновляет данные о существующем усыновителе в базе данных
> HTTP method - PUT/client-details
## getClientsWithExtraPeriod
Возвращает всех усыновителей с добавленным испытательным сроком
> HTTP method - GET/client-details/extra
## getActualClients
Возвращает всех усыновителей, которые должны каждый день присылать отчёты
> HTTP method - GET/client-details/actual
## getClientsWithoutTodayReport
Возвращает всех усыновителей, которые не прислали отчёт за сегодняшний день
> HTTP method - GET/client-details/without-today-report
## getClientsWithoutReportsForLastTwoDays
Возвращает всех усыновителей, которые не прислали отчёт за последние два дня
> HTTP method - GET/client-details/without-report
## getClientsWhoEndTheirTrialPeriod
Возвращает всех усыновителей, которые закончили испытательный период
> HTTP method - GET/client-details/end-trial-period
## getClientsWhoEndTheirExtra14Period
Возвращает всех усыновителей, которые закончили испытательный период сроком 14 дней
> HTTP method - GET/client-details/end-14-period
## getClientsWhoEndTheirExtra30Period
Возвращает всех усыновителей, которые закончили испытательный период сроком 30 дней
> HTTP method - GET/client-details/end-30-period
## getClientsInStatusWaitFoForDecision
Возвращает всех усыновителей, которые находятся в ожидании решения волонтёра по испытательному периоду
> HTTP method - GET/client-details/in-status-decision
## getClientsWhoMustGetDecision
Возвращает всех усыновителей, у которых волонтёр сменил статус для отправки соответствующего сообщения
> HTTP method - GET/client-details/decision
## deleteClientDetails
Удаляет информацию о усыновителе из базы данных по заданному идентификатору
> HTTP method - DELETE/client-details/{id}

# Pet Controller
## createPet
Создаёт нового питомца в базе данных
> HTTP method - POST/pet
## updatePet
Обновляет данные о существующем питомце в базе данных
> HTTP method - PUT/pet
## getPet
Возвращает питомца по petId
> HTTP method - GET/pet/get-pet
## getPetByType
Возвращает всех питомцев по признаку (Кот или Собака)
> HTTP method - GET/pet/get-pets
## deletePet
Удаляет информацию о питомце из базы данных по заданному идентификатору
> HTTP method - DELETE/pet/{id}

# Report Controller
## getReport
Возвращает отчёт из базы данных по заданному идентификатору
> HTTP method - GET/report/{id}
## deleteReport
Удаляет отчёт из базы данных по заданному идентификатору
> HTTP method - DELETE/report/{id}