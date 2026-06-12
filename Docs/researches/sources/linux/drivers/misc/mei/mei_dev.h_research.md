# Research: sources/linux/drivers/misc/mei/mei_dev.h

## Purpose
`mei_dev.h` is the central private header for the Intel Management Engine Interface core. It defines the common device, client, callback, DMA, timeout, state, and hardware-operation abstractions used by PCI, platform, bus, interrupt, and protocol code. The file is not a standalone implementation; it is the contract that lets hardware-specific MEI back ends plug into common character-device and MEI client-bus logic.

## Important APIs/data structures
Key state enums include `enum file_state`, `enum mei_dev_state`, `enum mei_dev_pxp_mode`, `enum mei_dev_reset_to_pxp`, `enum mei_file_transaction_states`, `enum mei_cb_file_ops`, and MEI power-gating enums. `struct mei_device` is the top-level object, containing device nodes, queues, locks, HBM capability flags, firmware status/version state, client lists, work items, PXP/GSC state, and the hardware-specific `ops`/`hw` tail allocation. `struct mei_cl` models an opened host client. `struct mei_me_client` represents a firmware client. `struct mei_cl_cb` carries queued file operations. `struct mei_hw_ops` is the key hardware vtable for reset/start, IRQ control, read/write buffer access, power gating, and firmware status.

## Control flow
Callers initialize a `mei_device` with `mei_device_init()` and hardware operations, then call lifecycle functions such as `mei_register()`, `mei_start()`, `mei_restart()`, `mei_stop()`, and `mei_deregister()`. Interrupt handlers use the generic entry points `mei_irq_read_handler()`, `mei_irq_write_handler()`, and `mei_irq_compl_handler()` after the hardware driver exposes raw buffer operations through `struct mei_hw_ops`. Inline helpers such as `mei_write_message()`, `mei_read_hdr()`, and `mei_hbuf_empty_slots()` funnel core code through the vtable.

## Dependencies
This header depends on Linux device, cdev, poll, MEI UAPI, and MEI client-bus headers. It also includes local `hw.h` and `hbm.h`, so HBM protocol types and hardware-facing definitions are required. Optional debugfs declarations depend on `CONFIG_DEBUG_FS`; runtime PM fields depend on `CONFIG_PM`.

## Integration points
Hardware drivers such as ME PCI, TXE, CSC, and VSC instantiate the `mei_device`, fill hardware-specific storage, and provide `mei_hw_ops`. MEI bus drivers use `__mei_cl_send()`, `__mei_cl_recv()`, and bus event helpers. PXP/GSC support consumes `pxp_mode`, `kind`, and `gsc_reset_to_pxp` state to coordinate graphics-security firmware behavior.

## Risks
The header centralizes lock-sensitive queues and state transitions; misuse of `device_lock`, read-completion locking, or client reference counts can break global MEI behavior. The `hw[]` flexible tail requires allocation large enough for each hardware back end. Several inline wrappers assume non-NULL vtable entries, so hardware drivers must provide a complete valid operations set except for explicitly optional methods such as `trc_status`.

## Test/build signals
Build coverage comes from MEI core and all MEI hardware drivers that include this header. Useful signals are successful compilation of `drivers/misc/mei`, probing of PCI/platform MEI devices, char device registration, MEI client-bus enumeration, suspend/resume, runtime PM, and debugfs/sysfs firmware-status reads.
