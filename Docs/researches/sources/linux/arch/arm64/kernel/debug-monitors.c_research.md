# Research: sources/linux/arch/arm64/kernel/debug-monitors.c

## Purpose
This file manages arm64 self-hosted debug monitor state, especially MDSCR_EL1 programming and single-step/breakpoint exception handling for both kernel and user contexts.

## Important APIs and Data Structures
- `debug_monitors_arch()`: reports the sanitized debug architecture version from `ID_AA64DFR0_EL1`.
- `mdscr_write()` / `mdscr_read()`: low-level MDSCR_EL1 accessors wrapped with DAIF masking.
- `enable_debug_monitors()` / `disable_debug_monitors()`: per-CPU refcounted toggles for MDE and KDE bits.
- `mde_ref_count`, `kde_ref_count`: per-CPU counts that allow nested users of debug monitors.
- `do_el0_softstep()`, `do_el1_softstep()`, `do_el0_brk64()`, `do_el1_brk64()`, `do_bkpt32()`: top-level exception handlers called from `entry-common.c`.
- `call_el1_break_hook()`: dispatch table for BRK-based handlers such as BUG, CFI, KASAN, KGDB, kprobes, and kretprobes.
- `user_*single_step()` and `kernel_*single_step()`: APIs used by ptrace, uprobes, and kernel debugging code to manipulate pending/active single-step state.

## Control Flow
Initialization is split. `create_debug_debugfs_entry()` exposes a `debug_enabled` toggle in debugfs, while `debug_monitors_init()` installs a CPU hotplug callback that clears the OS lock on each CPU through `clear_os_lock()`. An `early_param("nodebugmon")` can disable the runtime enable path early.

When a client wants debug monitors, `enable_debug_monitors()` increments per-CPU reference counts and sets `MDSCR_EL1_MDE` and optionally `MDSCR_EL1_KDE` if this is the first user. The disable path decrements the same counts and only clears bits when the final user leaves. This lets kgdb, ptrace, kprobes, and single-step logic share hardware state safely.

Exception handling is split by EL and trap type. EL0 soft-step first gives uprobes a chance, then sends `SIGTRAP` and rewinds single-step state for non-ptrace clients. EL1 soft-step prefers kgdb and otherwise warns, rearming the step bit in saved regs. BRK handling is more multiplexed: `call_el1_break_hook()` recognizes immediates for BUG, CFI, reserved-fault, KASAN, UBSAN, KGDB, kprobes, and kretprobes before `do_el1_brk64()` falls back to `die()`. AArch32 breakpoint decoding is handled in `try_handle_aarch32_break()` by fetching and classifying ARM or Thumb encodings from userspace memory.

## Dependencies
- Consumes sanitized feature information from `read_sanitised_ftr_reg()` in `cpufeature.c`.
- Depends on ptrace, uprobes, kgdb, kprobes, kasan, ubsan, and compat helpers depending on config.
- Hooked into exception entry through `entry-common.c`.
- Uses CPU hotplug, debugfs, and low-level sysreg access.

## Integration Points
- `entry-common.c` routes debug ESR classes here after entering the proper debug context.
- Ptrace and signal delivery observe its user-step and `SIGTRAP` behavior.
- Kernel instrumentation frameworks use BRK immediates recognized here as control transfer points.
- `kernel_enable_single_step()` and `kernel_disable_single_step()` are part of the in-kernel debugging API used by architectures and subsystems.

## Risks
- Per-CPU reference counting means preemption assumptions are critical; the code explicitly warns if called from preemptible context.
- The file handles many independent BRK consumers. Immediate-value collisions or dispatch order mistakes would misroute exceptions.
- User breakpoint emulation reads from userspace while classifying AArch32 instructions, so malformed or inaccessible instruction memory can affect detection.
- `debug_enabled` can suppress hardware enablement while callers still think they acquired monitor usage, which is intentional but easy to misunderstand during debugging.

## Test/Build Signals
- `fs_initcall(create_debug_debugfs_entry)` and `postcore_initcall(debug_monitors_init)` are the main lifecycle markers.
- Build surface changes significantly under `CONFIG_KGDB`, `CONFIG_KPROBES`, `CONFIG_KRETPROBES`, `CONFIG_UPROBES`, `CONFIG_COMPAT`, `CONFIG_KASAN_SW_TAGS`, `CONFIG_UBSAN_TRAP`, and `CONFIG_CFI`.
- Runtime signals include `Unexpected kernel single-step exception at EL1`, `Oops - BRK`, and successful delivery of `SIGTRAP` to EL0 tasks.
- No dedicated selftests live here; practical verification comes from ptrace stepping, kprobe/kgdb operation, and CPU hotplug clearing of the OS lock.
