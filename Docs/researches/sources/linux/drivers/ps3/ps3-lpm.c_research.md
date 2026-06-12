# Research: sources/linux/drivers/ps3/ps3-lpm.c

## Purpose
This file implements the PS3 Logical Performance Monitor driver. It exposes exported functions for Cell PMU-style counter access, signal routing, trace-buffer copying, bookmarks, and LPM open/close operations over PS3 LV1 hypercalls.

## Important APIs/Data Structures
`struct ps3_lpm_priv` is the singleton driver state containing open state, rights, node/PU IDs, LV1 LPM and outlet IDs, trace-buffer cache state, shadow PM registers, and the system-bus device. `struct ps3_lpm_shadow_regs` caches write-only PM control registers. Exported APIs include `ps3_set_bookmark()`, `ps3_set_pm_bookmark()`, counter read/write helpers, PM register read/write helpers, `ps3_set_signal()`, PM enable/disable helpers, interrupt helpers, `ps3_lpm_copy_tb()`, `ps3_lpm_copy_tb_to_user()`, `ps3_lpm_open()`, and `ps3_lpm_close()`.

## Control Flow
Probe enforces a single instance, allocates `lpm_priv`, and copies LPM IDs and rights from the PS3 system bus device. `ps3_lpm_open()` enforces single-open semantics, validates or allocates 128-byte-aligned trace-buffer cache memory, constructs the LV1 LPM object, and initializes shadow registers. Counter and control operations translate Linux PMU concepts to LV1 calls and shadow write-only state. `ps3_enable_pm()` starts LPM and may insert start bookmarks; `ps3_disable_pm()` inserts a stop bookmark, stops LPM, and records trace-buffer byte count. Trace-buffer copy routines repeatedly request LV1 copies into the aligned cache and then copy to kernel or user buffers. Remove calls `ps3_lpm_close()`, frees singleton state, and unregisters through the system bus driver.

## Dependencies
The driver depends on PS3 system bus registration, LV1 hypercall wrappers, Cell PMU definitions, PowerPC SPR/timebase helpers, SMP CPU ID helpers, user-copy helpers, and module lifecycle infrastructure.

## Integration Points
The driver registers as a `ps3_system_bus_driver` matching `PS3_MATCH_ID_LPM` and exports symbols for PS3/Cell performance-monitor consumers. It uses the PS3 platform device's LPM metadata and reports errors through the system-bus core device.

## Risks
The exported API is singleton-based; most functions assume `lpm_priv` and `lpm_priv->sbd` are valid, with `BUG_ON()` in helper paths. `ps3_lpm_remove()` calls `ps3_lpm_close()` unconditionally, which can destruct an LPM object even if open state is not established. Trace-buffer cache alignment is strict. Many invalid arguments trigger `BUG()` rather than recoverable errors. LV1 failures are translated inconsistently between zero returns, `-EINVAL`, and direct result-based logs.

## Test/Build Signals
Build output is `ps3-lpm` under `CONFIG_PS3_LPM` with exported GPL symbols. Runtime signals include successful system-bus match `PS3_MATCH_ID_LPM`, LV1 construct/destruct success, PM counter access without LV1 errors, and trace-buffer copy returning bytes after `ps3_disable_pm()`.
