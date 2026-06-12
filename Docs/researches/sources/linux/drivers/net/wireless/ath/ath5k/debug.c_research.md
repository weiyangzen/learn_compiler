# Research: sources/linux/drivers/net/wireless/ath/ath5k/debug.c

## Purpose

This file implements ath5k debugfs support and debug dump helpers when `CONFIG_ATH5K_DEBUG` is enabled. It exposes live register, beacon, debug-level, antenna, miscellaneous filter, EEPROM, frame error, ANI, queue, and 32 kHz clock controls under the device debugfs directory, and provides descriptor/rate/band dump functions used by the runtime.

## Important APIs/Data Structures

- `ath5k_debug_init_device()` creates the per-phy `ath5k` debugfs directory and all debug files.
- `ath5k_debug_dump_bands()`, `ath5k_debug_printrxbuffs()`, and `ath5k_debug_printtxbuf()` are callable instrumentation helpers used from `base.c`.
- `ath5k_debug` is a module parameter copied into `ah->debug.level`.
- `dbg_info[]` maps debug level bits to debugfs commands and descriptions.
- `struct eeprom_private` holds a vmalloc'd EEPROM snapshot for debugfs reads.
- Many `file_operations` tables implement small read/write debugfs control surfaces.

## Control Flow

- During device initialization, `ath5k_debug_init_device()` stores the module debug level and creates files such as `debug`, `registers`, `beacon`, `reset`, `antenna`, `misc`, `eeprom`, `frameerrors`, `ani`, `queue`, and `32khz_clock`.
- Read handlers format live state into fixed local buffers or seq files: selected registers, beacon timers, antenna stats, RX filter/opmode, frame error counters, ANI counters, queue lengths, and EEPROM bytes.
- Write handlers mutate state: toggling debug bits, enabling/disabling beacon register bits, scheduling reset work, changing antenna modes, clearing stats, changing ANI mode/threshold knobs, and stopping/waking mac80211 queues.
- EEPROM reads allocate a temporary snapshot at open time, expose it through `simple_read_from_buffer()`, then free it on release.
- Descriptor dump helpers inspect current RX/TX descriptors through `ah_proc_rx_desc()` and `ah_proc_tx_desc()` and print raw control/status words when descriptor debugging is enabled.

## Dependencies

- Linux debugfs, seq_file, module parameter, vmalloc, file operation, and user-copy helpers provide the debugfs infrastructure.
- `ath5k.h`, `base.h`, `reg.h`, and `debug.h` provide hardware state, buffer structures, register constants, and debug-level definitions.
- ANI helpers, antenna helpers, reset work, mac80211 queue APIs, and EEPROM bus hooks are invoked through declarations included by local headers.

## Integration Points

- `base.c` calls `ath5k_debug_init_device()` after hardware registration and calls descriptor/band dump helpers in channel setup, RX stop, TX drain, and descriptor diagnostics.
- The debug header replaces all functions with inline no-ops when `CONFIG_ATH5K_DEBUG` is disabled, so callers do not need their own conditional compilation.
- Userspace debugging tools can read and write the debugfs files under each wiphy's debugfs directory.
- EEPROM access depends on `ath5k_hw_nvram_read()` and the current bus operations.

## Risks

- Several debugfs writes directly mutate live hardware or driver state without taking the same locks as normal control paths, including beacon register writes, antenna mode changes, ANI knobs, and queue stop/wake.
- Fixed-size formatting buffers rely on length checks after `scnprintf()` accumulation; additions must preserve truncation safety.
- EEPROM debug reads trust the EEPROM size up to 4096 words; unusual hardware with bad size words can fail open or produce `-EINVAL`.
- Descriptor dump helpers call descriptor processing functions on live rings for observability, so they must stay read-oriented and avoid perturbing DMA-owned state.
- Debugfs entries are created without checking each return value, so missing files may not be obvious if debugfs creation fails.

## Test/Build Signals

- Build signal: compile with `CONFIG_ATH5K_DEBUG=y` to include this file and with it disabled to validate no-op stubs in `debug.h`.
- Runtime signal: `/sys/kernel/debug/ieee80211/phy*/ath5k/` should contain the expected files after device initialization.
- Runtime signal: writing `reset`, toggling `debug`, reading `registers`, `ani`, `queue`, and dumping `eeprom` should complete without warnings on active hardware.
- Failure signal: lockdep, WARNs from descriptor processing, or unexpected queue/rf behavior after debugfs writes indicate debug/control-path interaction issues.
