cmake_minimum_required(VERSION 3.10)

set(EXEC tty-ncclock)
project(${EXEC} LANGUAGES C)

set(CURSES_NEED_NCURSES TRUE)
find_package(Curses REQUIRED)

add_executable(${EXEC} ttyclock.c ttyclock.h)

target_include_directories(${EXEC} PRIVATE ${CURSES_INCLUDE_DIRS})
target_compile_options(${EXEC} PRIVATE -Wall)
target_link_libraries(${EXEC} PRIVATE ${CURSES_LIBRARIES})
