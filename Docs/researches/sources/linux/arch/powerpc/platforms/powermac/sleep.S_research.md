# Research: sources/linux/arch/powerpc/platforms/powermac/sleep.S

## Purpose
This assembly file provides the lowest-level PowerBook/PowerMac sleep and resume path for 32-bit Book3S systems. It saves CPU architectural state before PMU-triggered sleep, programs ROM-visible wake vectors for old and Core99 machines, enters the hardware sleep loop, and restores execution on wake.

## Important APIs and Data Structures
- `low_sleep_handler`: save-state and sleep-entry routine called late in the suspend sequence.
- `low_cpu_offline_self`: shared sleep/offline loop that flushes caches, disables relocation, programs sleep bits, and repeatedly re-enters low-power mode.
- Resume vectors: `core99_wake_up` and `grackle_wake_up`.
- `sleep_storage`: static buffer in `.bss` holding saved register state.
- Stack-layout constants `SL_*`: offsets for `MSR`, `SDR1`, SPRGs, BATs, timebase, preserved GPRs, LR, CR, and saved stack pointer.

## Control Flow
`low_sleep_handler` saves callee-saved registers, control state, `MSR`, `SDR1`, SPRGs, BATs, and a stable timebase into `sleep_storage`, then calls `__save_cpu_setup`. It writes wake metadata to physical low memory in the format expected by old ROMs (`0` and `4`) and Core99 ROMs (`0x80` and `0x84`), then falls through to `low_cpu_offline_self`. That routine calls `flush_disable_caches`, turns off data relocation, applies a 7450-specific ROM read workaround if needed, sets `HID0_SLEEP`, enables `MSR_POW`, and loops indefinitely until actual wake. On wake, `core99_wake_up` sanitizes `HID0` and `MSR`, locates the saved state, and passes into `grackle_wake_up`, which restores segment registers, CPU setup, FPU state, caches, BATs, `SDR1`, TLBs, timebase, saved GPRs, `MSR`, and the saved return address before `rfi`.

## Dependencies
- Calls helpers from elsewhere in low-level PowerPC code: `flush_disable_caches`, `__save_cpu_setup`, `__restore_cpu_setup`, `load_segment_registers`, `__init_fpu_registers`, and `__inval_enable_L1`.
- Uses feature-fixup and MMU-fixup macros to conditionalize high BAT state and 7450 workarounds.
- Assumes ROM-visible physical memory conventions and PowerMac firmware wakeup behavior.

## Integration Points
- This file is directly tied to PMU/PowerMac suspend flows and exports `low_cpu_offline_self` to C code through `pmac.h`.
- `cache.S` is a hard dependency because sleep/offline enters via its cache-flush routine.
- Resume code bridges firmware wake vectors back into the Linux virtual-memory and register state expected by the kernel.

## Risks
- The code runs with caches disabled or partially disabled, with relocation off, and before normal exception handling is safe.
- Wake-vector programming is firmware-specific and differs between old machines and Core99; changing those addresses or formats breaks resume.
- The saved-state layout is hand-maintained assembly ABI, so any mismatch with restore code is catastrophic.

## Test/Build Signals
- Built only when `CONFIG_PPC_BOOK3S_32` and one of the relevant PM/cpufreq/hotplug options is enabled; otherwise the main entry becomes a stub.
- `_ASM_NOKPROBE_SYMBOL` marks critical entry points as non-probeable, which is an instrumentation signal.
- Practical validation is successful suspend/resume and CPU offline/reonline behavior on supported 32-bit PowerMac hardware.
