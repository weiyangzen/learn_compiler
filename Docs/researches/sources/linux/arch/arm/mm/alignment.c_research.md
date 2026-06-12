# Research: sources/linux/arch/arm/mm/alignment.c
## Purpose
This file implements ARM alignment-fault handling and optional fixup/emulation for misaligned accesses. It decodes the faulting ARM, Thumb, and selected Thumb-2 load/store instructions, emulates the access in software when configured, exposes counters through `/proc/cpu/alignment`, and hooks the architecture fault table.

## Important APIs/Data Structures
- Global counters and mode state: `ai_user`, `ai_sys`, `ai_skipped`, `ai_half`, `ai_word`, `ai_dword`, `ai_multi`, `ai_usermode`, `cr_no_alignment`.
- Entry/registration points: `do_alignment()`, `alignment_init()`, `noalign_setup()`.
- Core helpers: `do_alignment_ldrhstrh`, `do_alignment_ldrdstrd`, `do_alignment_ldrstr`, `do_alignment_ldmstm`, `thumb2arm`, `do_alignment_t32_to_handler`.
- Procfs interface: `alignment_proc_show`, `alignment_proc_write`, `alignment_proc_ops`.

## Control Flow
`alignment_init()` optionally creates `/proc/cpu/alignment`, relaxes alignment handling on ARMv6+ unaligned-capable CPUs, and registers `do_alignment()` via `hook_fault_code()`. On a fault, `do_alignment()` fetches the faulting instruction from ARM or Thumb state, converts Thumb forms to equivalent ARM encodings where possible, selects a handler based on opcode class, emulates the access byte-by-byte with fault-safe helpers, updates writeback/base registers, advances IT state for Thumb, and either returns success, raises `SIGBUS`, or falls back to `do_bad_area()`. User-mode behavior is policy-driven by `ai_usermode`: warn, fix up, signal, or temporarily disable alignment trapping.

## Dependencies
The file depends on ARM fault infrastructure (`fault.h`, `mm.h`, `hook_fault_code`, `do_bad_area`), CPU control-register helpers (`get_cr`, `set_cr`, `CR_A`, `CR_U`), instruction-decoding helpers from `<asm/opcodes.h>`, and uaccess/no-fault read helpers for both user and kernel addresses. Procfs support is conditional on `CONFIG_PROC_FS`.

## Integration Points
`Makefile` builds it when `CONFIG_ALIGNMENT_TRAP=y`. It integrates with exception handling through fault-code hooks, with boot parsing through `__setup("noalign", ...)`, and with userspace observability via `/proc/cpu/alignment`. It also touches branch hardening by calling `harden_branch_predictor()` for certain user faults.

## Risks
This is one of the highest-risk files in the subset because it reimplements architectural memory semantics in software. Incorrect decoding, bad writeback reconstruction, or mishandled user/kernel access mode can corrupt register state or turn recoverable faults into silent data errors. The file also notes that the implementation is not portable to processors with late data abort handling.

## Test/Build Signals
Build signal is `CONFIG_ALIGNMENT_TRAP` and successful linkage against fault infrastructure. Runtime signals include `/proc/cpu/alignment` counters, correct `SIGBUS` delivery under signal mode, and successful transparent execution of fixup-eligible misaligned load/store sequences. There is no dedicated unit test in this file, so behavior is mainly verified through fault-path exercise.
