# Research: sources/linux/arch/mips/kernel/watch.c

## Purpose
This file manages MIPS hardware watch registers for Linux tasks. It installs per-thread watch state into CP0 watch registers, reads watch results back for debugger-visible state, clears active watchpoints, and probes how many watch registers and mask bits the CPU actually implements.

## Important APIs/Data Structures
- `mips_install_watch_registers(struct task_struct *t)` loads up to four saved watch registers from `t->thread.watch.mips3264`.
- `mips_read_watch_registers()` copies back watch hit state from CP0 into the current task's saved thread state.
- `mips_clear_watch_registers()` zeroes all implemented watchlo registers to prevent recursive watch exceptions.
- `mips_probe_watch_registers(struct cpuinfo_mips *c)` discovers supported watch count and capability masks.
- The main persistent data structure is `struct mips3264_watch_reg_state`, addressed through `task_struct.thread.watch.mips3264`.
- CPU-wide capabilities are stored in `struct cpuinfo_mips` fields such as `watch_reg_count`, `watch_reg_use_cnt`, and `watch_reg_masks[]`.

## Control Flow
- Installation is a simple fallthrough switch based on `current_cpu_data.watch_reg_use_cnt`: each supported register gets programmed with the saved watchlo value and a watchhi value that forces global-ASID matching and clears stale result bits.
- Readback mirrors the same fallthrough pattern, masking returned watchhi values down to supported control and IRW status bits.
- A special release-1 workaround handles CPUs that do not set IRW condition bits when a watch fires; in that case the code synthesizes them from the requested `watchlo` bits.
- Clearing uses `watch_reg_count` rather than `watch_reg_use_cnt`, so even unused but implemented watch registers are zeroed to avoid endless exception loops.
- Probing starts at watch register 0, writes candidate mask bits, reads them back, and stops when the chained `MIPS_WATCHHI_M` bit indicates there is no next register. It reports up to eight implemented watch registers even though only four are actively used.

## Dependencies
- Uses low-level CP0 accessors from `asm/watch.h` and `asm/processor.h`.
- Depends on thread-local watch storage embedded in `task_struct`.
- Relies on `current_cpu_data` for implementation limits and behavior flags.
- Uses `back_to_back_c0_hazard()` after CP0 writes during probe to ensure reads observe architecturally visible state.

## Integration Points
- Invoked by higher-level watchpoint, ptrace, and exception-handling code to synchronize thread state with hardware.
- The probe results populate CPU capability metadata that determines how many watch registers other subsystems may safely use.
- Readback behavior is designed so user-space debuggers can inspect which access type triggered the watch exception.

## Risks
- The active install/read paths support at most four watch registers even when hardware reports more, so advanced CPUs lose some debugging capacity here by design.
- Incorrect `watch_reg_use_cnt` or `watch_reg_count` values trigger `BUG()`, making capability corruption fatal rather than recoverable.
- The release-1 fallback fabricates IRW condition bits, which is pragmatic for debuggers but not a precise hardware report.
- The code assumes direct CP0 watch register programming is always valid once the CPU advertises `MIPS_CPU_WATCH`.

## Test/Build Signals
- No local tests exist; the strongest runtime signal is whether hardware watchpoints trigger correctly and whether user-visible watch status matches expectations after `mips_read_watch_registers()`.
- Probe success is encoded in `cpuinfo_mips` fields, which downstream code can inspect.
- The presence of `BUG()` branches makes misdetected watch capabilities obvious during bring-up.
