# Research: sources/linux/drivers/scsi/bfa/bfa_ioc_ct.c

## Purpose
`bfa_ioc_ct.c` implements Catapult and Catapult2 ASIC-specific IOC backends. It provides shared CT firmware usage-count locking and failure synchronization, plus distinct register maps, port mapping, interrupt-mode configuration, LPU read-status handling, MSI-X setup workaround, PLL/memory initialization, NFC handling, MAC reset, flash-enable behavior, and firmware-state accessors.

## Important APIs/Data Structures
- `bfa_ioc_set_ct_hwif()` and `bfa_ioc_set_ct2_hwif()` install CT and CT2-specific `struct bfa_ioc_hwif_s` tables.
- `bfa_ioc_set_ctx_hwif()` fills common CT-family callbacks for firmware lock/unlock, failure notification, ownership reset, fail synchronization, and firmware-state accessors.
- `bfa_ioc_ct_firmware_lock()` and `bfa_ioc_ct_firmware_unlock()` maintain a firmware usage counter protected by `ioc_usage_sem_reg`.
- `bfa_ioc_ct_reg_init()` maps CT mailbox, heartbeat, firmware-state, PSS, PLL, semaphore, usage, fail-sync, SRAM, halt, and error registers.
- `bfa_ioc_ct2_reg_init()` maps the CT2 register layout, including CT2-specific semaphore, firmware state, PLL control, mailbox, and LPU read-status registers.
- `bfa_ioc_ct_map_port()` reads `FNC_PERS_REG` and extracts per-function port mapping; `bfa_ioc_ct2_map_port()` reads `CT2_HOSTFN_PERSONALITY0`.
- `bfa_ioc_ct_isr_mode_set()` changes function personality bits between INTA and MSI-X for CT.
- `bfa_ioc_ct2_poweron()` applies a CT2 MSI-X vector table defaulting workaround.
- `bfa_ioc_ct_pll_init()` and `bfa_ioc_ct2_pll_init()` perform CT-family clock, reset, memory, interrupt, and firmware-state initialization.

## Control Flow
Generic IOC attach chooses either CT or CT2 setup. Both routes first install common CT-family callbacks, then override PLL init, register init, port mapping, and optional features. CT exposes an interrupt-mode setter; CT2 leaves `ioc_isr_mode_set` as `NULL` but adds `ioc_lpu_read_stat`.

Firmware lock flow acquires the usage semaphore, reads the usage counter, and treats zero usage as first ownership: it sets usage to one, releases the semaphore, clears fail sync, and succeeds. If usage is nonzero, it verifies the current firmware state is not uninitialized, compares the running firmware against the driver, and either rejects mismatch or increments the usage counter. Unlock decrements the same counter under the semaphore.

Failure synchronization uses `ioc_fail_sync` split into low acknowledgment bits and high required bits. Join sets this function's required bit; ack sets this function's acknowledged bit; leave clears both. Completion succeeds immediately if no acks are present, or when required and acknowledged masks match. On full completion, ack bits are cleared and both IOC firmware-state registers are marked failed.

CT PLL init configures FC versus FCoE mode, resets firmware states, masks and clears interrupts, enables SCLK/LCLK PLLs, releases memory reset, handles PMM reset in non-FC mode, and starts/stops EDRAM BIST. CT2 PLL init branches on WGN/NFC status: it may use direct clock reset and flash enable, wait for NFC running and request NFC clock reset, or halt NFC and perform local reset. It then applies an ATC workaround, masks mailbox interrupts, conditionally clears stale command statuses, initializes memory, and resets CT2 firmware states.

## Dependencies
The file includes `bfad_drv.h`, `bfa_ioc.h`, `bfi_reg.h`, and `bfa_defs.h`. It depends heavily on BFI register constants, bit masks, firmware-state values, ASIC mode values, IOC type checks, and common IOC helper routines. Kernel dependencies include MMIO accessors, delay loops, and `WARN_ON()`.

## Integration Points
- Implements `bfa_ioc_set_ct_hwif()`, `bfa_ioc_set_ct2_hwif()`, `bfa_ioc_ct2_poweron()`, `bfa_ioc_ct_pll_init()`, and `bfa_ioc_ct2_pll_init()` declared by `bfa_ioc.h`.
- Supplies register pointers in `ioc->ioc_regs` that generic IOC mailbox, heartbeat, firmware-state, semaphore, and SRAM code will use.
- Shares firmware lock, unlock, and fail-sync semantics across CT and CT2 while allowing distinct register offsets and clock bring-up.
- Uses `bfa_ioc_is_cna()` to decide whether heartbeat-failure notification should halt LL firmware paths or raise `err_set`.

## Risks
- Usage-count locking depends on correct semaphore acquisition and release ordering. A mismatch can leak firmware ownership or allow incompatible firmware users.
- `ioc_fail_sync` bit packing is subtle; corruption of required or acknowledged bit fields can either block recovery or falsely declare synchronization complete.
- CT and CT2 share a common static setup helper but use separate static hardware-interface tables. Any added hook must be set in the appropriate table and safely left `NULL` only where generic callers check it.
- CT2 clock/NFC initialization has multiple hardware-state branches and busy-wait loops; incorrect status interpretation can leave NFC, PLLs, MACs, or flash access in the wrong state.
- Several warning conditions are runtime-only (`WARN_ON`) rather than hard errors, so automated validation should watch kernel logs.

## Test/Build Signals
Build signals include signature compatibility with `struct bfa_ioc_hwif_s` and availability of all CT/CT2 register constants. Runtime signals should cover CT and CT2 attach, port-id mapping, firmware usage counter increment/decrement, firmware mismatch rejection, failure synchronization across functions, CT interrupt-mode toggling, CT2 LPU read-status acknowledgment, CT2 power-on MSI-X vector setup, and successful IOC boot following both PLL init paths.
