# Research: sources/linux/drivers/acpi/acpica/exoparg3.c

## Purpose
Provides executor support for triadic AML opcodes. In practice this file is narrow: it handles `Fatal`, ignores unexpected `External`, and implements `Mid` substring/sub-buffer extraction.

## Important APIs/Data Structures
- `acpi_ex_opcode_3A_0T_0R` and `acpi_ex_opcode_3A_1T_1R` are the only exported executor entry points.
- `struct acpi_signal_fatal_info` packages `Fatal()` arguments for OS signaling.
- Buffer/string result construction uses `acpi_ut_create_internal_object`, raw allocation via `ACPI_ALLOCATE_ZEROED`, and target writeback through `acpi_ex_store`.

## Control Flow
`acpi_ex_opcode_3A_0T_0R` switches on the opcode. For `Fatal`, it copies three integer operands into `acpi_signal_fatal_info`, logs a BIOS error, signals the OS with `acpi_os_signal`, and either aborts AML with `AE_ERROR` or returns success if `ACPI_CONTINUE_ON_FATAL` is configured. For `External`, it logs an unexpected execution but otherwise returns success. `acpi_ex_opcode_3A_1T_1R` only handles `Mid`: it allocates a result object of the same type as the source, clamps the requested index/length to the source size, allocates a fresh backing buffer where needed, copies the requested slice, sets the validity flag, stores the result into the target operand, and then publishes the same object as the implicit return.

## Dependencies
Relies on `accommon.h`, `acinterp.h`, `acparser.h`, `amlcode.h`, and `acoutput.h`. It delegates target semantics to `acpi_ex_store` and fatal delivery to the OS abstraction.

## Integration Points
Connects the AML interpreter to OS fatal handling through `acpi_os_signal(ACPI_SIGNAL_FATAL, ...)`. `Mid` integrates with the store layer and with the operand resolver because it assumes the dispatcher has already guaranteed a source type of string or buffer.

## Risks
The `Fatal` path intentionally crosses subsystem boundaries and may return while shutdown is underway, which explains the conditional hard error return. `Mid` manages its own dynamic buffer and reuses the common string fields for both strings and buffers, so mistakes in length/clamp logic or cleanup would show up as leaks or truncated copies.

## Test/Build Signals
Compile-time behavior changes under `ACPI_CONTINUE_ON_FATAL`, making that macro a key build signal. Runtime signal quality comes from fatal-path logging plus AML coverage for `Mid` with zero length, out-of-range indexes, and buffer versus string sources.
