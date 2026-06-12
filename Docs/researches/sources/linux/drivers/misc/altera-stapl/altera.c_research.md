# Research: sources/linux/drivers/misc/altera-stapl/altera.c

## Purpose
Implements the Altera Jam/STAPL firmware bytecode interpreter and public `altera_init()` entry point for FPGA programming through JTAG.

## Important APIs/Data Structures
`enum altera_fpga_opcode` defines the VM instruction set. `struct altera_procinfo` records action procedure metadata for debug logging. `altera_execute()` is the interpreter, `altera_get_note()`, `altera_check_crc()`, `altera_get_file_info()`, and `altera_get_act_info()` parse firmware metadata, and `altera_init()` wires firmware, config, action selection, CRC/debug output, and execution.

## Control Flow
`altera_init()` allocates temporary buffers and `struct altera_state`, chooses a caller-provided JTAG callback or optional LPT fallback, checks CRC, logs notes/actions when debug is enabled, then calls `altera_execute()`. The interpreter parses Jam headers, allocates symbol arrays, decompresses compressed Boolean arrays with `altera_shrink()`, selects action procedures for version 2 files, and loops over bytecode opcodes. Arithmetic, stack, variable, branch, print, array, wait, and JTAG scan opcodes mutate VM state or call `altera-jtag.c` helpers. On completion or error it frees JTAG buffers and dynamically allocated arrays.

## Dependencies
Depends on firmware blobs, unaligned endian accessors, allocation/string helpers, `<misc/altera.h>` for configuration, and local decompression/JTAG headers. Optional default transport depends on `CONFIG_HAS_IOPORT`.

## Integration Points
External callers pass `struct altera_config` and firmware to exported `altera_init()`. The action string selects a Jam STAPL action. All hardware movement is delegated to the JTAG helper layer and ultimately `config->jtag_io()`.

## Risks
The interpreter handles untrusted firmware-like bytecode with many manual bounds checks; missed symbol, stack, or section bounds can become memory-safety issues. Debug print handling and action string matching are permissive. The CRC result is logged but not used to stop execution in `altera_init()`.

## Test/Build Signals
Build should verify exported `altera_init()` and all opcode helper references link. Runtime tests should include valid Jam v1/v2 files, unknown action handling, malformed CRC/headers, compressed arrays, stack overflow paths, and JTAG scan opcodes with a mock callback.
