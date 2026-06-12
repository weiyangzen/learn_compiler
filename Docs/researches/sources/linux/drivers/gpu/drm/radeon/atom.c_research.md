# Research: sources/linux/drivers/gpu/drm/radeon/atom.c

## Purpose

`atom.c` implements the Radeon AtomBIOS parser and bytecode executor. It validates the BIOS image, locates the master command and data tables, indexes indirect I/O methods, runs AtomBIOS command tables, and exposes helpers for ASIC initialization, command/data table header parsing, and firmware scratch allocation.

The file is the execution engine behind the public declarations in `atom.h`. Its main job is to translate firmware table opcodes into reads, writes, arithmetic, branching, delays, and nested table calls against Radeon driver callbacks and interpreter state.

## Important APIs/Data Structures

`atom_exec_context` is the per-table execution frame. It stores the global `atom_context`, parameter-space and workspace pointers/sizes, the table start address, nested parameter shift, loop detection state, and an abort flag.

`atom_execute_table(struct atom_context *ctx, int index, uint32_t *params, int params_size)` is the normal public executor. It serializes scratch access with `scratch_mutex`, then delegates to `atom_execute_table_scratch_unlocked`.

`atom_execute_table_scratch_unlocked(...)` serializes interpreter state with `ctx->mutex`, resets per-execution global state (`data_block`, `reg_block`, `fb_base`, `io_mode`, `divmul`), and calls `atom_execute_table_locked`.

`atom_execute_table_locked(...)` decodes a command table header, allocates workspace storage, and dispatches bytecode through `opcode_table` until end-of-table, an invalid opcode, or an abort condition.

`atom_parse(struct card_info *card, void *bios)` validates BIOS magic strings, captures the command/data table offsets, indexes indirect I/O tables, prints the BIOS name, and returns an initialized `atom_context`.

`atom_asic_init(struct atom_context *ctx)` builds parameter space from firmware default SCLK/MCLK values and executes the AtomBIOS init command. On older ASIC families it also invokes the speed fan control command when present.

`atom_parse_data_header(...)` and `atom_parse_cmd_header(...)` expose table metadata lookup for other Radeon AtomBIOS code.

`atom_allocate_fb_scratch(struct atom_context *ctx)` reads the firmware VRAM usage table when available and allocates the interpreter scratch buffer used by AtomBIOS FB-window operations.

The static source/destination helpers (`atom_get_src_int`, `atom_get_dst`, `atom_put_dst`, and skip/direct variants) are central to operand decoding. They support register, parameter-space, workspace, firmware data, scratch framebuffer, immediate, PLL, and memory-controller operands.

## Control Flow

Parsing starts in `atom_parse`. The function allocates `atom_context`, checks the legacy BIOS marker, ATI marker, and ATOM ROM marker, then records the master command and data table offsets. It calls `atom_index_iio` to build a 256-entry table of indirect I/O method entry points.

Execution starts at `atom_execute_table`, which takes both scratch and interpreter locks before entering `atom_execute_table_locked`. The locked executor reads the table base from the master command table, decodes table length, workspace size, and parameter-space size, allocates a workspace array, then loops over opcodes. For each opcode it prints debug information when enabled, checks the abort flag, dispatches to `opcode_table[op].func`, and stops on `ATOM_OP_EOT` or an invalid/zero opcode.

Operand flow is split from opcode flow. Opcode handlers use `atom_get_dst` to read a destination value plus its saved full-width backing value, use `atom_get_src` or `atom_get_src_direct` to read source operands, perform the operation, then use `atom_put_dst` to merge aligned writes back into the target. Alignment is controlled by the AtomBIOS attribute byte and the `atom_arg_mask`, `atom_arg_shift`, `atom_dst_to_src`, and `atom_def_dst` tables.

Branching uses comparison state stored in the global context (`cs_equal`, `cs_above`). `atom_op_compare` and `atom_op_test` set this state, while `atom_op_jump` consumes it. Jump execution includes loop detection: repeatedly jumping to the same target for more than five seconds sets `abort`, which causes the executor to return `-EINVAL`.

Nested table calls are handled by `atom_op_calltable`, which executes another command table under the same lock using a shifted view of the caller's parameter space. If the nested execution fails, the current frame is marked aborted.

## Dependencies

The file depends on Linux kernel facilities for allocation, delays, logging, mutex-protected callers, unaligned little-endian parameter reads, jiffies timing, and string helpers. It also uses DRM logging and sleep-state helpers.

Local include dependencies are `atom.h`, `atom-names.h`, `atom-bits.h`, and `radeon.h`. `atom-bits.h` provides BIOS byte access macros such as `U8`, `U16`, `CU16`, and `CSTR`. `atom-names.h` supplies debug names for opcode, table, and I/O mode logging. `radeon.h` supplies Radeon device and family details used by indirect I/O and ASIC init paths.

Hardware access is indirect through `struct card_info` callbacks stored in `atom_context`: register, I/O register, memory controller, and PLL read/write hooks. The interpreter does not directly own the low-level MMIO implementation.

Firmware structure dependencies include AtomBIOS constants and table layouts from headers included by `atom.h`, including command/data table IDs and structures such as `_ATOM_VRAM_USAGE_BY_FIRMWARE`.

## Integration Points

The primary integration point is Radeon driver initialization: the driver constructs `card_info`, calls `atom_parse` with the BIOS image, allocates scratch through `atom_allocate_fb_scratch`, and uses `atom_execute_table` or `atom_asic_init` to run firmware-provided command tables.

Command table execution integrates with register, PLL, MC, and indirect I/O callback implementations supplied by the surrounding Radeon driver. Opcode destinations such as `ATOM_ARG_REG`, `ATOM_ARG_PLL`, and `ATOM_ARG_MC` map bytecode operations to those callbacks.

The scratch framebuffer window integrates firmware table operations with a kernel-allocated buffer. `ATOM_ARG_FB` reads/writes use `ctx->fb_base` and `ctx->scratch`, while `scratch_mutex` serializes callers that could otherwise share that state.

The command/data header helpers integrate with other AtomBIOS consumers that need table revisions and payload offsets without executing bytecode.

Debug integration is controlled by the global `atom_debug` variable and `ATOM_DEBUG` build-time macro. Debug output uses opcode/table name arrays when indexes are in range.

## Risks

BIOS reads are mostly unchecked. The executor trusts command/data table offsets, opcode streams, and operand encodings from firmware, so malformed BIOS images can drive out-of-bounds reads unless earlier validation or hardware provenance prevents it.

The scratch bounds checks compare `fb_base + idx * 4` against `scratch_size_bytes`, but the equality case can still index one word beyond the allocated byte range. Any changes around FB-window handling should audit this boundary carefully.

Some I/O modes are explicitly unimplemented (`PCI` and `SYSIO`), and several opcodes only log `unimplemented!` (`repeat`, `savereg`, `restorereg`, `debug`). Firmware requiring those paths would not be faithfully interpreted.

The interpreter keeps some state in the shared `atom_context`. Correct lock ordering and use of `atom_execute_table` versus `atom_execute_table_scratch_unlocked` matter because command execution resets and mutates global fields such as `data_block`, `reg_block`, `fb_base`, `io_mode`, `divmul`, and comparison flags.

Indirect I/O indexing assumes valid method opcode lengths and termination. A malformed IIO table can cause the indexer to walk beyond the intended firmware region.

Delay opcodes may sleep or busy-wait depending on context. Calling execution paths from inappropriate contexts could cause latency or scheduling issues.

## Test/Build Signals

Build signals include successful compilation of `atom.c` with the Radeon DRM driver, visible AtomBIOS constants and structures from `atom.h`, and matching callback prototypes in `struct card_info`.

Runtime signals include successful BIOS parsing with a printed `ATOM BIOS: ...` message, successful execution of `ATOM_CMD_INIT` during `atom_asic_init`, and absence of `Invalid BIOS magic`, `Invalid ATI magic`, `Invalid ATOM magic`, `Bad IO mode`, out-of-range PS/WS, or scratch bounds errors.

Behavioral validation should cover representative command tables that exercise register writes, PLL/MC access, workspace and parameter-space reads/writes, nested `CALLTABLE`, conditional jumps, data-block changes, indirect I/O methods, and scratch FB-window operations. A malformed or looping table should trigger the five-second loop abort path rather than hanging indefinitely.
