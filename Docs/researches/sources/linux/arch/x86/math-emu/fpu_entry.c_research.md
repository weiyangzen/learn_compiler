# Research: sources/linux/arch/x86/math-emu/fpu_entry.c

## Purpose
Implements the main entry path for software x87 emulation, including instruction fetch, prefix parsing, address-mode setup, opcode dispatch, exception-to-signal behavior, and memory-vs-register instruction routing.

## Important APIs/Data Structures
The main public entry points are `math_emulate(struct math_emu_info *info)` and `math_abort(struct math_emu_info *info, unsigned int signal)`. Key local structures are the `st_instr_table[]` function-pointer dispatch table, `type_table[]` for register-op prechecks, and `fpu_addr_modes`/`struct address` values that carry segment/address-size decoding state.

## Control Flow
`math_emulate()` binds `FPU_info`, determines VM86/protected/flat execution mode from saved registers, parses valid instruction prefixes, fetches the FPU opcode/modrm bytes, handles pending x87-summary exceptions, then splits execution into memory-form and register-form instructions. Memory forms compute an effective address via `get_address.c` and either perform inline arithmetic/load logic or delegate to `FPU_load_store()`. Register forms validate stack state from `type_table[]` and then invoke the selected handler from `st_instr_table[]`. On completion it updates saved instruction/operand addresses unless suppressed.

## Dependencies
Depends broadly on Linux signal/uaccess/trap state, x86 FPU task-state APIs, and nearly every emulator helper header: `fpu_system.h`, `fpu_emu.h`, `exception.h`, `control_w.h`, and `status_w.h`.

## Integration Points
This file is the subsystem hub. All opcode handlers, address decoders, load/store helpers, exception code, and task-state macros feed into it; externally, it integrates with Linux trap handling by converting emulation failures into `SIGFPE`, `SIGSEGV`, or `SIGILL`.

## Risks
It mixes user-memory fetches, segmentation logic, architectural corner cases, and instruction semantics in one path, so state corruption can emerge from many angles. Prefix validation and mode decoding are especially delicate because wrong decisions here misinterpret all subsequent bytes.

## Test/Build Signals
No tests are embedded. Strong signals include the exhaustive internal tables, explicit `PARANOID` internal error codes, and the fact that this file is the only declared runtime entry point in the subsystem comment.
