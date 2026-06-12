# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/cn23xx_vf_device.c

## Purpose
This file implements CN23XX virtual-function hardware support for LiquidIO. It maps the VF BAR, discovers PF/VF identity and ring allocation, programs VF-accessible IQ/OQ registers, handles MSI-X and mailbox interrupts, performs PF/VF handshake, requests PF-assisted FLR, and installs VF operations into `octeon_device->fn_list`.

## Important APIs/Data Structures
- `struct octeon_cn23xx_vf` stores the VF configuration pointer.
- Exported functions are `cn23xx_vf_ask_pf_to_do_flr()`, `cn23xx_octeon_pfvf_handshake()`, `cn23xx_setup_octeon_vf_device()`, and `cn23xx_vf_get_oq_ticks()`.
- VF setup functions program global input/output registers, per-IQ and per-OQ DMA rings, mailbox registers, queue enable/disable, interrupts, and read-index updates.
- PF/VF handshake uses `struct octeon_mbox_cmd`, `oct->pfvf_hsword`, and LiquidIO version fields.

## Control Flow
- `cn23xx_setup_octeon_vf_device()` maps BAR0, reads queue control register zero to discover PF number, VF number, and rings per VF, clamps rings to PF-provided limits and CPU count, loads the CN23XX config, and installs VF operation callbacks.
- Device-reg setup resets VF IO queues, clears doorbells/counters, writes input control masks and interrupt thresholds, and configures output queue ordering, snoop, endian, and pointer mode bits.
- Per-queue setup writes IQ/OQ ring base addresses and sizes, then stores doorbell, instruction-count, packet-sent, and credit register MMIO pointers.
- The PF/VF handshake sends `OCTEON_VF_ACTIVE`, waits for a mailbox callback, copies PF-provided parameters, updates instruction queue packet kind, and rejects incompatible PF/VF major versions.
- MSI-X handling reports packet input/output interrupts and dispatches mailbox work when queue-zero mailbox bits are present.

## Dependencies
- LiquidIO common, IQ/DROQ, response manager, Octeon device, main, and mailbox headers.
- CN23XX VF register definitions from `cn23xx_vf_regs.h`.
- Workqueues, atomics, PCI BAR mapping helpers, MMIO CSR helpers, and netdevice logging.

## Integration Points
- VF main code uses the installed `fn_list` callbacks for queue setup, device register setup, MSI-X interrupt handling, read-index updates, queue enable/disable, interrupt control, and mailbox lifecycle.
- PF/VF communication depends on `octeon_mailbox` and the PF side implemented in `cn23xx_pf_device.c`.
- `oct->pfvf_hsword` bridges PF-provided clock and packet-kind values into VF queue programming and timing.

## Risks
- VF queue count is constrained by PF-provided `rings_per_vf`; using stale or unchecked counts can address registers outside the VF allocation.
- Handshake timeout or major-version mismatch blocks VF bring-up and must be surfaced clearly.
- Mailbox interrupt processing is tied to queue zero; changes to vector layout must preserve that assumption or update dispatch.
- Interrupt enable/disable loops use `num_oqs` for input interrupt programming, so queue-count assumptions deserve careful review when IQ and OQ counts differ.

## Test/Build Signals
- Build signals require `CONFIG_LIQUIDIO_VF` selecting shared LiquidIO core and resolving exported VF setup symbols.
- Runtime signals include successful BAR0 mapping, PF/VF identity discovery, PF handshake completion, queue enablement, MSI-X packet interrupts, mailbox interrupts, and PF-assisted FLR requests.
