# Research: sources/linux/drivers/scsi/megaraid/megaraid_ioctl.h

## Purpose

`megaraid_ioctl.h` defines the user-management ABI and in-kernel common management module interfaces for MegaRAID drivers. It describes old and new ioctl command concepts, the internal `uioc_t` packet that low-level drivers consume, HBA information formats, DMA pool bookkeeping, and adapter registration APIs exported by the management module.

## Important APIs/Data Structures

- Debug levels `CL_ANN`, `CL_DLEVEL1`, `CL_DLEVEL2`, and `CL_DLEVEL3` feed the `con_log` macro.
- Ioctl constants include `MEGAIOCCMD`, `USCSICMD`, data direction flags, operation codes such as `MBOX_CMD`, `GET_DRIVER_VER`, `GET_N_ADAP`, `GET_ADAP_INFO`, `GET_CAP`, and `GET_STATS`, and legacy/new packet markers.
- `uioc_t` is the central internal management packet. It contains userspace-visible fields, kernel-only saved user pointers, passthrough DMA storage, list linkage, completion callback, attached DMA buffer, pool index, and timeout state. It is aligned to 1024 bytes.
- `struct uioc_timeout` pairs a kernel timer with a `uioc_t`.
- `mraid_hba_info_t` is a 256-byte-aligned HBA information response for newer code.
- `mcontroller_t` is the older application-facing controller information format.
- `mm_dmapool_t` describes one DMA data-buffer pool with one preallocated buffer plus locking.
- `mraid_mmadp_t` is the registration object low-level drivers pass to the common management module. It carries unique ID, driver type, private driver data, timeout, max ioctl count, PCI device, low-level issue callback, global-list linkage, KIOC pool, mailbox list, passthrough pool, and data DMA pools.
- Exported APIs are `mraid_mm_register_adp`, `mraid_mm_unregister_adp`, and `mraid_mm_adapter_app_handle`.

## Control Flow

The intended ioctl path is:

1. A low-level driver registers a `mraid_mmadp_t` with `mraid_mm_register_adp`.
2. Userspace opens the management misc device and sends an old MIMD-style ioctl packet.
3. The management module converts it into a `uioc_t`, attaches DMA buffers, and invokes `issue_uioc`.
4. The low-level driver either handles driver info requests directly or queues a mailbox command.
5. Completion calls `uioc_t::done`, after which the management module copies status/data back to the old userspace format.

## Dependencies

- Includes kernel types, semaphores, and timers.
- Includes `mbox_defs.h` for mailbox, passthrough, and firmware structure definitions.
- Depends on low-level drivers honoring `issue_uioc(unsigned long, uioc_t *, uint32_t)` and invoking `uioc_t::done`.
- Uses `LSI_DBGLVL`, which each including module must bind to its own debug variable.

## Integration Points

- `megaraid_mm.c` implements the exported registration and ioctl dispatch APIs declared here.
- `megaraid_mbox.c` registers with the management module using `mraid_mmadp_t`, handles `GET_ADAP_INFO` and `MBOX_CMD`, and calls `mraid_mm_adapter_app_handle` for sysfs attributes.
- `megaraid_mm.h` defines the deprecated `mimd_t` packet that is converted into `uioc_t`.
- Firmware packet fields inside `uioc_t::cmdbuf` are interpreted as `mbox64_t`.

## Risks

- The header exposes both an unsupported "new" extended ioctl signature and the actually handled old packet path; userspace compatibility expectations can be confusing.
- `uioc_t` mixes user pointers, DMA memory, callbacks, timer state, and list linkage, so lifetime and timeout handling must be precise.
- The KIOC pool uses semaphores and callback completion; failing to call `done` can block ioctl callers.
- Data length handling relies on fixed DMA pool sizes from 4 KiB to 64 KiB; larger transfers fail.
- Several structures require exact alignment for old 32-bit applications on 64-bit kernels.

## Test/Build Signals

- Build signals include exported symbol resolution between `megaraid_mm.o` and `megaraid_mbox.o`.
- Runtime validation should include `GET_DRIVER_VER`, `GET_N_ADAP`, `GET_ADAP_INFO`, normal mailbox data transfer, passthrough transfer, timeout behavior, and low-level adapter unregister.
- Compatibility testing should include 32-bit userspace on a 64-bit kernel because pointer padding is explicit in the old ioctl format.
- Security validation should confirm that only privileged users can reach the management device and that all user copies are bounds-checked.
