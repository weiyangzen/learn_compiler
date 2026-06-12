# Research: sources/linux/arch/riscv/kernel/patch.c

## Purpose
Implements the generic live text/data patching backend for RISC-V kernel code, used by ftrace, jump labels, kprobes, and other text modification clients.

## Important APIs/Data Structures
- Core low-level writers `__patch_insn_set()` and `__patch_insn_write()`.
- Public wrappers `patch_text_set_nosync()`, `patch_insn_write()`, `patch_text_nosync()`, `patch_text()`.
- MMU mapping helpers `patch_map()` and `patch_unmap()`.
- Stop-machine coordination via `struct patch_insn`, `patch_text_cb()`, and `riscv_patch_in_stop_machine`.

## Control Flow
Under MMU builds, writes into kernel text or strict-RWX module text temporarily map the backing physical page through fixmap slots, patch up to two pages at a time, flush local icache for the touched range, and unmap. Higher-level wrappers chunk larger spans into repeated low-level operations and optionally flush the global icache range afterward. `patch_text()` is the fully synchronized path: while holding `text_mutex`, it runs `stop_machine_cpuslocked()` so one CPU performs the write and all others wait until the patched bytes are visible, then each waiting CPU flushes its local icache before execution resumes.

## Dependencies
Depends on fixmap, cacheflush, stop_machine, strict module RWX page lookup, and global `text_mutex` conventions shared with tracing and jump-label code.

## Integration Points
This file is the common patching substrate for `ftrace.c`, `jump_label.c`, and any other RISC-V text modification logic in the subset.

## Risks
- Live patching correctness depends on both mapping and synchronization details; partial writes or stale icache state can crash arbitrary CPUs.
- The stop-machine exemption around `lockdep_assert_held(&text_mutex)` is deliberate and easy to misuse if copied elsewhere.

## Test/Build Signals
- `NOKPROBE_SYMBOL` annotations show these routines must stay out of probe instrumentation.
- Different behavior under `CONFIG_MMU` and `CONFIG_STRICT_MODULE_RWX` is a key configuration signal.
