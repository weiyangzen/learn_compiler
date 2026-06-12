# Research: sources/linux/arch/m68k/ifpsp060/src/isp.S

## Purpose
`isp.S` is the main 68060 integer software package trap handler. It receives unimplemented integer instruction exceptions, decodes the trapped opcode stream, emulates the unsupported instruction in software, and either resumes execution or converts the original exception frame into trace, CHK, divide-by-zero, or access-error frames as required.

## Important APIs/data structures
- `_060ISP_TABLE`: exported branch table for package entry points and host-supplied callouts. Early table entries branch to package handlers such as `_isp_unimp`, `_isp_cas`, `_isp_cas2`, and related CAS completion/restart hooks.
- Stub callouts: `_real_chk`, `_real_divbyzero`, `_real_trace`, `_real_access`, `_isp_done`, `_real_cas`, `_real_cas2`, `_real_lock_page`, `_real_unlock_page`, and the `_imem_*`/`_dmem_*` accessors all indirect through offsets in `_060ISP_TABLE`. This is the file’s core host-OS integration mechanism.
- Exception-frame locals: `LOCAL_SIZE`, `EXC_ISR`, `EXC_IPC`, `EXC_IVOFF`, `EXC_DREGS`, `EXC_AREGS`, `EXC_EXTWPTR`, `EXC_OPWORD`, `EXC_EXTWORD`, `EXC_CC`, and several scratch offsets define a shadow register file plus instruction decode workspace.
- Special-condition flags in `SPCOND_FLG`: `mia7_flg`, `mda7_flg`, `ichk_flg`, `idbyz_flg`, `restore_flg`, and `immed_flg` capture edge cases that alter exit behavior or restoration logic.
- Major emulation helpers: `_calc_ea`, `_moveperipheral`, `_chk2_cmp2`, `_div64`, `_mul64`, `_compandset`, `_compandset2`, plus the in-file CAS/CAS2 core implementations between `_CASLO` and `_CASHI`.

## Control flow
The primary entry `_isp_unimp` allocates a 96-byte frame, snapshots user-visible registers, captures `a7` according to user/supervisor mode, stores a CCR copy and instruction pointer, then fetches the trapped opcode/extension words through `_imem_read_long`. It decodes the operation into two groups:
- Group 1: `mul64` and `div64`
- Group 2: `movep`, `chk2`/`cmp2`, `cas`, and `cas2`

After dispatching to the relevant helper, `_isp_unimp` inspects `SPCOND_FLG` and mode bits to choose one of several exits:
- `uieh_done`: normal completion, restore registers, optionally tail to `_real_trace`, otherwise patch the stacked PC and branch to `_isp_done`
- `uieh_chk_trap`: rewrite the exception frame as a CHK frame and branch to `_real_chk`
- `uieh_divbyzero` / `uieh_divbyzero_a7`: rewrite the frame as divide-by-zero and branch to `_real_divbyzero`
- `uieh_trace` / `uieh_trace_a7`: rewrite the frame as trace and branch to `_real_trace`
- `isp_dacc` / `isp_iacc`: construct access-error frames and branch to `_real_access`

`_calc_ea` is the shared effective-address decoder. It uses the opcode mode/reg field to jump through `tbl_ea_mode`, supports plain indirect, pre/post increment/decrement, displacement, indexed, PC-relative, absolute, immediate, and memory-indirect forms, and uses `_imem_read_*` / `_dmem_read_long` plus `isp_iacc` / `isp_dacc` on failure. It also records enough state in `EXC_SAVREG` and `EXC_SAVVAL` to roll back `-(An)` and `(An)+` if a later access faults.

Instruction-specific helpers then build on `_calc_ea`:
- `_moveperipheral` emulates `movep` byte-by-byte with `_dmem_read_byte` / `_dmem_write_byte`.
- `_chk2_cmp2` loads bounds, normalizes sizes to longword semantics, reconstructs condition codes, and sets `ichk_flg` for trap-worthy `chk2` failures.
- `_div64` and `_mul64` implement the same arithmetic algorithms seen in `ilsp.S`, but source operands can come from registers, memory, or immediate instruction data, and results are written back into the saved register file in the exception frame.
- `_compandset` and `_compandset2` decode `cas`/`cas2`, lock operand pages through host callouts, and tail into either external or in-file locked core emulators.

The bottom third of the file is the software-locked CAS/CAS2 core. `_isp_cas` and `_isp_cas2` disable interrupts, switch `SFC/DFC` to user or supervisor data space, pre-load address-translation/cache state with `plpaw`/`plpar`/`cpushl`, assert bus lock via `BUSCR`, perform aligned or split misaligned `movs` reads/writes, then restore machine state and return through `_isp_cas_finish` or `_isp_cas2_finish`. `_isp_cas_restart`, `_isp_cas_terminate`, and `_isp_cas_inrange` support restart and fault-routing logic from host access-error handlers.

## Dependencies
- Heavy reliance on host-provided callouts via `_060ISP_TABLE`: memory reads/writes, page lock management, final exception exits, and optionally external CAS/CAS2 cores.
- Assumes privileged 68060-only instructions and registers such as `movc`, `plpaw`, `plpar`, `cpushl`, `movs`, `BUSCR`, `SFC`, and `DFC`.
- Algorithmically depends on internal helpers being re-entrant with the stack-frame layout exactly as defined at the top of the file.

## Integration points
- This file is designed to sit directly beneath an OS’s unimplemented-integer exception vector. The OS must enter `_isp_unimp` first for these faults.
- The callout stubs make the package portable across operating systems: hosts can decide how instruction/data memory is accessed, how access errors are surfaced, and whether CAS/CAS2 use the bundled core or a replacement implementation.
- `_isp_cas_inrange` gives external access-error handlers a way to determine whether a faulting PC belongs to the package’s CAS/CAS2 critical sections.
- `_isp_cas_restart` and `_isp_cas_terminate` are explicit re-entry points for fault recovery after locked emulation attempts.

## Risks
- The correctness of normal exits depends on exact exception-frame rewriting. Small mistakes in stacked SR/PC/vector offsets or `a7` special-case handling would cause control-flow corruption on `rte`.
- `_calc_ea` mutates saved register state for pre/post-indexed addressing and relies on `isp_restore` for rollback on faults; missed restore paths would leave architectural registers wrong after an access error.
- CAS/CAS2 emulation is highly hardware-specific and timing-sensitive. It assumes privileged access to cache/ATC/bus-lock controls and that `_real_lock_page` has made all touched pages resident before entering the locked region.
- The file assumes `SFC` and `DFC` are equal on entry to CAS restart/terminate paths, and comments note that this is an assumption rather than a checked invariant.
- Because the package mixes decode, state save/restore, memory-fault translation, and host callbacks in one assembly file, maintenance risk is high: modifying one path can easily break another exit mode.

## Test/build signals
- Large structured comment blocks document each exported helper’s API, expected inputs/outputs, and algorithm, indicating this file was shipped as a standalone emulation package rather than ad hoc kernel assembly.
- The presence of both internal arithmetic implementations and external callout stubs suggests two validation layers: local behavioral equivalence of instruction emulation and system-level validation of frame conversion plus memory-fault handling.
- `_isp_cas_inrange`, restart/terminate hooks, and bundled CAS/CAS2 critical sections are strong signals that integration testing against real or emulated access faults is expected during bring-up.
- No embedded test harness exists in this file, so practical build/test evidence must come from assembling the package successfully and exercising it through trap injection or higher-level diagnostics such as the surrounding 060 package tests.
