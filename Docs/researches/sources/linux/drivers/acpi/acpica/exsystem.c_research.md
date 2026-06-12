# Research: sources/linux/drivers/acpi/acpica/exsystem.c

## Purpose
Wraps OS synchronization and timing services so AML execution can block, sleep, stall, and manipulate event objects without violating interpreter locking rules.

## Important APIs/Data Structures
- `acpi_ex_system_wait_semaphore` and `acpi_ex_system_wait_mutex` implement wait-with-interpreter-release behavior.
- `acpi_ex_system_do_stall` and `acpi_ex_system_do_sleep` implement AML timing primitives.
- `acpi_ex_system_signal_event`, `acpi_ex_system_wait_event`, and `acpi_ex_system_reset_event` operate on `ACPI_TYPE_EVENT` operand objects.
- Interpreter lock choreography uses `acpi_ex_exit_interpreter` and `acpi_ex_enter_interpreter`.

## Control Flow
Semaphore and mutex waits first try a non-blocking acquisition. If the OS returns `AE_TIME`, the routines release the interpreter locks, perform the blocking wait with the requested timeout, log wakeup status, and reacquire the interpreter. `Stall` validates the requested delay against ACPICA’s compatibility threshold, warns once above the ACPI-spec 100 microsecond guidance, errors above 255 microseconds, and otherwise delegates to `acpi_os_stall`. `Sleep` always releases the interpreter, clamps the request to `ACPI_MAX_SLEEP`, sleeps through the OS layer, and then reacquires the interpreter. Event helpers signal, wait on, or replace the backing semaphore inside the event object.

## Dependencies
Includes `accommon.h` and `acinterp.h`. Depends on the OS abstraction for semaphores, mutexes, stall/sleep primitives, and semaphore creation/deletion, plus interpreter lock helpers in `exutils.c`.

## Integration Points
These routines are called from opcode executors handling `Sleep`, `Stall`, `Wait`, `Signal`, `Reset`, and synchronization objects. Their interpreter-release behavior is a critical integration point because AML execution correctness depends on not holding namespace/interpreter locks across blocking OS waits.

## Risks
If interpreter locks are not released/reacquired in the exact right order, blocking AML can deadlock the namespace or corrupt execution state. `ResetEvent` replaces the semaphore wholesale, which is simple but assumes no external references rely on the old OS object. Stall timing intentionally permits some spec violation for firmware compatibility.

## Test/Build Signals
There are strong debug prints around blocking wakeups and once-only warnings/errors for oversize stall requests. Useful coverage includes timed-out waits, immediate-acquire fast paths, sleep clamping, event reset followed by wait/signal, and concurrent interpreter activity during blocking calls.
