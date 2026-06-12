# Research: sources/linux/samples/hung_task/hung_task_tests.c

## Purpose

Kernel sample module that creates debugfs files designed to trigger hung-task diagnostics through mutex, semaphore, and rwsem contention.

## Important APIs and Data Structures

Uses debugfs directory/files, file `.read` operations, `DEFINE_MUTEX`, `DEFINE_SEMAPHORE`, `DECLARE_RWSEM`, `guard(mutex)`, `down()/up()`, `down_read()/up_read()`, `down_write()/up_write()`, `msleep_interruptible()`, and `simple_read_from_buffer()`.

## Control Flow

Init creates `/sys/kernel/debug/hung_task` files. Reading a file takes the corresponding lock and sleeps for 256 seconds before returning dummy data; concurrent readers block on the same lock type and can enter hung-task detector paths. Exit removes the debugfs tree.

## Dependencies

Depends on debugfs, lock primitives, hung-task detector configuration for observable warnings, and module init/exit support.

## Integration Points

Built by `CONFIG_SAMPLE_HUNG_TASK`; users trigger scenarios by reading the debugfs files from two or more processes.

## Risks

The file intentionally can freeze tasks long enough to trigger warnings or panic depending on system settings; it should only be used on test systems; missing checks for individual debugfs file creation are acceptable for a sample but limit diagnostics.

## Test and Build Signals

Build with sample hung task enabled. Runtime signals are debugfs files present, second reader blocking as expected, hung-task messages naming the lock class, and clean debugfs removal.
