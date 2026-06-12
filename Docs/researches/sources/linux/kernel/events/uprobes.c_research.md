# Research: sources/linux/kernel/events/uprobes.c

## Purpose
This file implements generic user-space probes. It registers probes by inode and file offset, patches mapped executable pages with software breakpoints, manages execute-out-of-line instruction slots, dispatches entry and return handlers, and tracks probe state across mmap, munmap, fork, exec, and task exit.

## Important APIs and Data Structures
Core structures include `struct uprobe`, keyed in `uprobes_tree` by inode and offset; `struct delayed_uprobe`, used when SDT reference-counter mappings are not yet present; `struct xol_area`, which backs execute-out-of-line slots; `struct uprobe_task`, which tracks per-task active probes and return instances; and `struct return_instance`, which records uretprobe state. Important public APIs include `uprobe_register()`, `uprobe_unregister_nosync()`, `uprobe_unregister_sync()`, `uprobe_apply()`, `uprobe_mmap()`, `uprobe_munmap()`, `uprobe_clear_state()`, `uprobe_start_dup_mmap()`, `uprobe_end_dup_mmap()`, `uprobe_dup_mmap()`, `uprobe_copy_process()`, `uprobe_notify_resume()`, `uprobe_pre_sstep_notifier()`, `uprobe_post_sstep_notifier()`, and `uprobes_init()`.

## Control Flow
Registration validates consumers, mapping support, offsets, and alignment, allocates or reuses a `struct uprobe`, adds the consumer, scans existing VMAs, and installs breakpoints where filters match. Breakpoint installation copies and analyzes the original instruction, sets `MMF_HAS_UPROBES`, then writes the architecture software-breakpoint opcode into an anonymous COW page. On a trap, `handle_swbp()` finds the active uprobe by current mm address, runs entry handlers, prepares return-probe state if needed, and either skips or single-steps the original instruction out of line. Single-step completion returns through `uprobe_notify_resume()`, calls architecture post-XOL fixups, frees the XOL slot, and restores pending signal delivery.

## Dependencies
The file depends on memory-management internals, VMA interval trees, page-cache access, GUP, MMU notifiers, folio walking, RCU Tasks Trace, SRCU for uretprobe lifetime, task work, timers, architecture uprobe hooks, and signal/ptrace register helpers. It also relies on mm flags such as `MMF_HAS_UPROBES` and `MMF_RECALC_UPROBES` to avoid unnecessary scans.

## Integration Points
Mmap paths call `uprobe_mmap()` to install probes into newly mapped executable VMAs and process delayed reference-counter increments. Munmap paths call `uprobe_munmap()` to mark mm state for recalculation. Trap notifiers set `TIF_UPROBE`, and resume-to-user paths call `uprobe_notify_resume()`. Consumers integrate through `struct uprobe_consumer` entry and return callbacks, optional filters, and handler return codes requesting removal or ignoring return handlers.

## Risks
This code is race-heavy: unregister can overlap traps, mmap insertion, and consumer callback execution, so RCU/SRCU grace periods are required before freeing consumers or uprobes. Instruction patching must avoid page-table races, userfaultfd write-protect issues, huge-page mappings unsupported by the PTE-only writer, and stale reference-counter updates. Return-probe depth is bounded, and XOL slots can block waiting for space. If a matching uprobe disappears while a breakpoint instruction remains, the handler may restart execution or signal `SIGTRAP`/`SIGILL` depending on the observed state. The source snapshot shows duplicated `return ret;` in `update_ref_ctr()`, which is harmless dead code but a maintenance signal.

## Test and Build Signals
Build success requires architecture definitions for breakpoint opcodes and uprobe hooks, plus MM features used by folio walking and special mappings. Runtime signals include successful probe registration on executable private mappings, correct breakpoint insertion/removal during mmap and unregister, handler invocation on trap, return-handler invocation through the trampoline, XOL slot allocation and release, and clean `uprobe_clear_state()`/`uprobe_free_utask()` cleanup on exec or exit.
