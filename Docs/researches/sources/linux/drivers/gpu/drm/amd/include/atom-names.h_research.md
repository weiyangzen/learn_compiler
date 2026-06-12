# Research: sources/linux/drivers/gpu/drm/amd/include/atom-names.h

## Purpose

`atom-names.h` provides optional debug-name tables for AMD AtomBIOS opcodes, command/data tables, and I/O spaces. When `ATOM_DEBUG` is enabled, these arrays let interpreter or parser diagnostics print human-readable names instead of numeric IDs.

When `ATOM_DEBUG` is not enabled, the header defines the table counts as zero and emits no arrays, keeping non-debug builds free of these string tables.

## Important APIs/Data Structures

The header includes `atom.h` and is guarded by `ATOM_NAMES_H`.

Under `ATOM_DEBUG`, it defines:

`ATOM_OP_NAMES_CNT` as `123` and `atom_op_names[]` with opcode names such as `MOVE_REG`, arithmetic/logical variants, jumps, delay operations, table calls, masking, save/restore, XOR/shift variants, `DEBUG`, and `CTB_DS`.

`ATOM_TABLE_NAMES_CNT` as `74` and `atom_table_names[]` with AtomBIOS command-table names such as `ASIC_Init`, clock-setting tables, output/encoder controls, CRTC operations, I2C helpers, power/voltage functions, memory training, and display output controls.

`ATOM_IO_NAMES_CNT` as `5` and `atom_io_names[]` with I/O domain names `MM`, `PLL`, `MC`, `PCIE`, and `PCIE PORT`.

Without `ATOM_DEBUG`, only the three count macros are defined, all to zero.

## Control Flow

The control flow is entirely preprocessor-driven. If `ATOM_DEBUG` is defined at compile time, the string arrays are compiled into each including translation unit. Otherwise, the arrays are omitted.

Runtime consumers are expected to bounds-check numeric opcode, table, or I/O identifiers against the corresponding count macro before indexing into a name array. The header itself does not provide lookup functions or fallback behavior.

## Dependencies

The direct dependency is `atom.h`, which defines AtomBIOS constants and context used by surrounding parser/interpreter code. The string tables must remain aligned with the opcode and table index values from that AtomBIOS interface.

The arrays are declared `static char *`, so each including translation unit receives an internal-linkage copy when debug mode is active. The header depends on consumers accepting that duplication for debug builds.

## Integration Points

This header integrates with AtomBIOS debug tracing and diagnostics. It is useful when logging bytecode execution, command-table calls, indirect I/O spaces, or parser failures.

It is not part of the hardware programming path directly. Its value is observability: matching numeric AtomBIOS operations to stable names during development and troubleshooting.

## Risks

The main risk is table drift. If AtomBIOS opcode IDs or command-table indices change without updating these arrays and count macros, debug output will name the wrong operation or hide a valid entry behind an out-of-range count.

Because the arrays are raw `char *` tables rather than lookup helpers, consumers must handle bounds checks. Indexing with firmware-provided values without checking the count macro can read past the table in debug builds.

The non-debug path defines counts as zero. Code that assumes arrays always exist or forgets to guard debug-only name lookups will fail to compile or behave differently across build configurations.

## Test/Build Signals

Build signals include compiling both with and without `ATOM_DEBUG`. The debug build should resolve the arrays and counts; the non-debug build should not reference omitted arrays.

Runtime validation consists of debug logs showing correct opcode, table, and I/O names for known AtomBIOS bytecode. Static review should verify `ATOM_OP_NAMES_CNT`, `ATOM_TABLE_NAMES_CNT`, and `ATOM_IO_NAMES_CNT` match the number and order of array entries.
