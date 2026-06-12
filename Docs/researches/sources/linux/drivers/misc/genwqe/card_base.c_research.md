# Research: sources/linux/drivers/misc/genwqe/card_base.c

## Purpose

This file is the base PCI and lifecycle implementation for the IBM GenWQE accelerator driver. It owns PCI matching/setup/removal, device allocation, class/debugfs registration, service startup/shutdown coordination, health monitoring, recovery, SR-IOV configuration, and PCI error recovery callbacks.

## Important APIs/Data Structures

- `genwqe_device_table` matches IBM GenWQE PF/VF PCI IDs, subsystem IDs, and class codes.
- `class_genwqe` creates the `genwqe` device class and sets default device-node permissions to `0666`.
- `genwqe_devices[]` tracks allocated card descriptors by card index.
- `struct genwqe_dev` is allocated in `genwqe_dev_alloc()` and defined in `card_base.h`.
- Major lifecycle helpers are `genwqe_pci_setup()`, `genwqe_start()`, `genwqe_stop()`, `genwqe_pci_remove()`, `genwqe_probe()`, and `genwqe_remove()`.
- Recovery helpers include `genwqe_bus_reset()`, `genwqe_recover_card()`, `genwqe_platform_recovery()`, and `genwqe_reload_bistream()`.
- Health monitoring is implemented by `genwqe_health_thread()` and start/stop wrappers.
- PCI error integration uses `genwqe_err_handler`.

## Control Flow

- Module init registers the GenWQE class, creates the top-level debugfs directory, and registers the PCI driver.
- PCI probe initializes CRC state, allocates a card descriptor, stores it as PCI driver data, maps PCI resources, reads hardware IDs, starts services, and starts the health thread for privileged functions.
- PCI setup enables memory access, reserves BARs, selects a 64-bit or 32-bit DMA mask, enables bus mastering, maps BAR0, records total VFs, and validates SLU/application IDs.
- `genwqe_start()` reads IDs, captures FFDC data on privileged functions, handles fatal-error reload cases, sets up the service layer, applies hardware tweaks and timeout registers, and creates the character device.
- `genwqe_stop()` finishes the DDCB queue, removes the character device, releases the service layer, disables SR-IOV for privileged functions, and frees FFDC buffers.
- The health thread periodically checks GFIR/FIR state, logs and clears informational FIRs, recovers from fatal GFIRs when supported, handles user-requested bitstream reload state, and shuts down services on unrecoverable failures.
- PCI error callbacks stop services on error detection, request reset when appropriate, rebuild PCI setup after slot reset, and restart services on resume.
- Module exit unregisters the PCI driver, removes debugfs, and unregisters the class.

## Dependencies

- Linux PCI core, DMA mask APIs, PCI reset/SR-IOV/error recovery APIs, and BAR mapping helpers.
- Kthreads, wait queues, delays, debugfs, and device class infrastructure.
- GenWQE internal headers `card_base.h` and `card_ddcb.h`.
- Cross-file GenWQE functions for service-layer setup, queue handling, char-device creation, sysfs/debugfs, register access, FFDC capture, traps, CRC, and app ID reading.

## Integration Points

- PCI subsystem binds GenWQE devices through the ID table and calls probe/remove/error callbacks.
- Character-device creation is delegated to `genwqe_device_create()` and produces user-visible GenWQE device nodes.
- Debugfs state is rooted under the top-level `genwqe` directory created here.
- SR-IOV requests flow through `genwqe_sriov_configure()`.
- Platform recovery integrates with PCIe fundamental reset and, on enabled platforms, with PCI channel/offline behavior.
- Service-layer and DDCB code are called as lifecycle dependencies but implemented in other GenWQE files.

## Risks

- Start/stop paths must be idempotent enough for health-thread failures, PCI errors, and remove paths that may call stop more than once.
- Recovery can unmap/remap BARs and reset PCI functions, so any stale MMIO access outside the controlled lifecycle would be dangerous.
- Health monitoring uses raw MMIO reads; platform error handling may only notice failures after a non-raw read.
- Privileged/PF detection depends on VF status and the ability to read privileged registers, which affects access to FFDC, SR-IOV, and health monitoring.
- Several hardware workarounds depend on bitstream version fields; incorrect thresholds could mask errors or skip required recovery.
- Device nodes default to world-readable/writable permissions, so user-space access policy is intentionally broad.

## Test/Build Signals

- Build signal: linked into `genwqe_card.o` by the GenWQE Makefile and requires all cross-file GenWQE symbols to resolve.
- Probe signal: successful PCI bind should map BAR0, read SLU/APP IDs, create the character device, and start the health thread on privileged functions.
- Recovery signal: error injection flags can simulate hardware read failures, bus reset failure, and GFIR states.
- SR-IOV signal: enabling/disabling VFs should call `genwqe_sriov_configure()` and program VF job timers first.
- Teardown signal: remove, PCI error recovery, and fatal health-thread shutdown should not leak BAR mappings, class devices, FFDC buffers, or card descriptors.
