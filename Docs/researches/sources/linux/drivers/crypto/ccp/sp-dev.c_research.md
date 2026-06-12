# Research: sources/linux/drivers/crypto/ccp/sp-dev.c

## Purpose
Implements the top-level Secure Processor aggregation layer shared by CCP and PSP subdevices. It tracks all discovered SP instances, arbitrates shared IRQs, delegates init/destroy/suspend/resume/restore to child drivers, and owns module init/exit for PCI or platform transports.

## Important APIs/Data Structures
- `sp_alloc_struct()` allocates the per-device `struct sp_device`.
- `sp_init()`, `sp_destroy()`, `sp_suspend()`, `sp_resume()`, and `sp_restore()` are the main lifecycle entrypoints used by bus-specific drivers.
- `sp_request_ccp_irq()` / `sp_request_psp_irq()` and matching free functions manage either independent IRQs or a shared `sp_irq_handler()`.
- Global state includes `sp_units`, `sp_unit_lock`, and the monotonically increasing `sp_ordinal`.

## Control Flow
- New devices are linked into the global `sp_units` list via `sp_add_device()` during `sp_init()`.
- If both CCP and PSP share one IRQ, the SP layer registers a single top-level ISR (`sp_irq_handler()`) and dispatches to child handlers conditionally; otherwise each child gets its own IRQ registration.
- `sp_init()` initializes CCP first if present, then PSP if present. `sp_destroy()` performs the reverse teardown order.
- `sp_restore()` restores PSP state first, then resumes CCP, matching the dependency that some PSP children need restoration after hibernate/restore.
- Module init selects PCI registration on x86 and platform-driver registration on arm64, with `psp_pci_init()`/`psp_pci_exit()` layered around the SP PCI driver where PSP support is enabled.

## Dependencies
- Depends on `ccp-dev.h`, `sev-dev.h`, and `sp-dev.h`, but the latter carries most compile-time feature gating for whether CCP or PSP code is actually present.
- Uses Linux module, IRQ, list, and locking infrastructure.

## Integration Points
- Bus-specific files (`sp-pci.c`, `sp-platform.c`) allocate `struct sp_device`, populate transport details and vdata, then call into this file.
- PSP master-device discovery ultimately routes through `sp_get_psp_master_device()`, which scans the global SP list and invokes bus-provided master-selection callbacks.

## Risks
- Shared-IRQ handling depends on child handlers being set and cleared consistently; incorrect teardown ordering could free a shared IRQ too early or leak it.
- `sp_init()` ignores child return values after CCP init starts unless the child itself handles cleanup, so cross-child partial-init behavior relies on subordinate implementations.
- The global device list and master-device scan are simple but central assumptions for multi-device systems.

## Test/Build Signals
- Module init/exit logic is strongly architecture- and config-dependent.
- Runtime testing should cover shared-IRQ and split-IRQ hardware, plus suspend/resume/restore on systems with PSP and CCP both present.
- Successful driver attach is observable through child notices rather than a large amount of top-level logging in this file.
