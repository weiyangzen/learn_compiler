# Research: sources/linux/drivers/scsi/bfa/bfa_ioc_cb.c

## Purpose
`bfa_ioc_cb.c` implements the Crossbow ASIC-specific IOC backend. It fills the common IOC hardware-interface table with Crossbow register mapping, firmware-lock checks, failure notification, synchronized failure processing, ownership reset, and PLL initialization. The file isolates Crossbow register layout and join-bit semantics from the generic IOC lifecycle.

## Important APIs/Data Structures
- `bfa_ioc_set_cb_hwif()` populates the static `hwif_cb` table and assigns it to `ioc->ioc_hwif`.
- `bfa_ioc_cb_firmware_lock()` checks current and alternate IOC firmware states and compares the running firmware version with the driver image through `bfa_ioc_fwver_get()` and `bfa_ioc_fwver_cmp()`.
- `bfa_ioc_cb_reg_init()` maps `struct bfa_ioc_regs_s` fields to Crossbow BAR offsets for mailbox, heartbeat, firmware state, PSS, PLL, semaphore, SRAM, and error registers.
- `bfa_ioc_cb_map_port()` maps the IOC port id directly from PCI function number.
- `bfa_ioc_cb_sync_start()`, `bfa_ioc_cb_sync_join()`, `bfa_ioc_cb_sync_leave()`, `bfa_ioc_cb_sync_ack()`, and `bfa_ioc_cb_sync_complete()` implement Crossbow failure synchronization using join bits embedded in firmware state registers.
- `bfa_ioc_cb_pll_init()` resets firmware states, masks/clears host interrupts, toggles SCLK/LCLK PLL reset and bypass bits, waits with `udelay()`, and returns `BFA_STATUS_OK`.

## Control Flow
During IOC attach, common code calls `bfa_ioc_set_cb_hwif()`, which installs Crossbow handlers. Later, `ioc_reg_init` maps register pointers based on `bfa_ioc_pcifn()` and `ioc->port_id`; `ioc_map_port` sets `port_id` to the PCI function. Firmware locking first reads current and alternate firmware states. An uninitialized current IOC is accepted immediately; otherwise firmware version mismatch is rejected if the alternate IOC is not disabled.

Failure synchronization starts by checking the Crossbow join mask in the current IOC state. If stale join bits are present, both current and alternate firmware states are reset to `BFI_IOC_UNINIT` and synchronization succeeds. Normal failure join/leave operations set or clear this IOC's join bit. Acknowledgment marks the current IOC state as `BFI_IOC_FAIL`. Completion succeeds when current state is reset/init/disabled/memtest/op, or when the alternate state is fail/disabled/uninit/initing/memtest.

PLL initialization explicitly resets both IOC state registers to uninitialized while preserving join bits, masks and clears function interrupts, drives PLL soft-reset/bypass/control sequences, delays for lock timing, clears pending interrupt status again, and releases logic soft reset.

## Dependencies
The file includes `bfad_drv.h`, `bfa_ioc.h`, `bfi_reg.h`, and `bfa_defs.h`. It depends on register constants such as `HOSTFN*_LPU*`, `BFA_IOC*_STATE_REG`, `APP_PLL_*`, `HOST_SEM*`, `PSS_*`, and `ERR_SET_REG`, plus firmware-state constants and Crossbow join masks declared through included BFI headers. It also depends on MMIO accessors (`readl`, `writel`), delay helpers (`udelay`), tracing (`bfa_trc`), and common IOC helper APIs declared in `bfa_ioc.h`.

## Integration Points
- Implements the `bfa_ioc_set_cb_hwif()` hook declared in `bfa_ioc.h`.
- Supplies `bfa_ioc_cb_pll_init()`, also declared in `bfa_ioc.h`.
- Uses `struct bfa_ioc_s` and `struct bfa_ioc_regs_s` fields that generic IOC code later consumes for mailbox traffic, heartbeat checks, firmware state updates, and hardware semaphores.
- Coordinates with generic firmware-version comparison and firmware-state management through `bfa_ioc_fwver_get()`, `bfa_ioc_fwver_cmp()`, and `ioc_hwif` callbacks.

## Risks
- The static `hwif_cb` table is mutated on each setup call. Since it is shared process-wide, changes to backend assignment must remain deterministic and not depend on per-IOC state stored in the table.
- `bfa_ioc_cb_join_pos()` currently uses a fixed shift expression rather than PCI function-specific position; if the mask semantics change, failure synchronization can break across functions.
- `bfa_ioc_cb_ownership_reset()` writes `1` to clear a hardware semaphore only after a read; this read-before-write ordering is critical because writing an unlocked semaphore could lock it.
- Empty firmware-unlock and ISR-mode handlers are intentional for this backend, but generic users must tolerate no-op behavior.
- PLL initialization uses hard-coded register sequences and delays; incorrect ordering can leave firmware state, interrupts, or clocks inconsistent.

## Test/Build Signals
Build validation should confirm this file compiles with the Crossbow register constants and matches `struct bfa_ioc_hwif_s` function signatures. Runtime signals include successful Crossbow IOC attach, BAR register mapping, firmware mismatch rejection, clean enable after stale join-bit recovery, heartbeat-failure notification through `err_set`, ownership reset without semaphore inversion, and successful boot after `bfa_ioc_cb_pll_init()`.
