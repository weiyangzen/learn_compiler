# Research: sources/linux/drivers/scsi/megaraid.h

## Purpose

`megaraid.h` is the legacy MegaRAID driver header. It collects the constants, packed firmware mailbox layouts, inquiry/configuration records, ioctl wire formats, command state bits, adapter soft state, I/O port macros, and local function prototypes used by the older `megaraid` SCSI RAID driver family. Unlike the newer mailbox driver headers in `sources/linux/drivers/scsi/megaraid/`, this file is a monolithic contract for both firmware-facing data and Linux SCSI-facing state.

## Important APIs/Data Structures

- `mbox_t`, `mbox64_t`, `struct mbox_out`, and `struct mbox_in` define the 32-bit and 64-bit firmware mailbox handshake. The packed layout and volatile status fields are part of the hardware ABI.
- `mega_passthru` and `mega_ext_passthru` describe physical/logical passthrough SCSI commands, including request sense storage, CDB bytes, scatter-gather count, and transfer address/length.
- `mega_sglist` and `mega_sgl64` are firmware scatter-gather descriptors for 32-bit and 64-bit DMA.
- Legacy `scb_t` stores one queued command: command index, state flags, list linkage, raw mailbox, Linux `struct scsi_cmnd`, DMA handles, scatter-gather storage, and passthrough storage.
- Inquiry/configuration structures such as `mega_product_info`, `mega_inquiry3`, `mraid_inquiry`, `mraid_ext_inquiry`, `disk_array_40ld`, and `disk_array_8ld` mirror controller firmware responses.
- User ABI structures include `struct uioctl_t`, `struct mcontroller`, `megacmd_t`, `nitioctl_t`, and `megastat_t`.
- `adapter_t` is the core controller soft state for the legacy driver. It tracks PCI resources, mailbox memory, SCSI host, command lists, DMA buffers, feature flags, logical drive/channel maps, internal command synchronization, and clustering support.
- Port macros such as `issue_command`, `irq_state`, `irq_ack`, `irq_enable`, and `irq_disable` wrap I/O mapped register access.

## Control Flow

This header does not execute code, but it defines the flow expected by the legacy driver:

1. Probe code allocates and fills `adapter_t`, mailbox memory, DMA buffers, and SCB lists.
2. SCSI commands are converted into `scb_t` instances containing firmware mailboxes or passthrough packets.
3. Issued commands move through `SCB_FREE`, `SCB_ACTIVE`, `SCB_PENDQ`, and `SCB_ISSUED`; abort/reset paths set `SCB_ABORT` or `SCB_RESET`.
4. Interrupt handlers read mailbox status and completed command IDs, then completion code uses the SCB table to finish Linux SCSI commands.
5. Internal and user ioctl commands reuse firmware mailbox constants and `megacmd_t`/`nitioctl_t` layouts.

## Dependencies

- Kernel headers: `linux/spinlock.h`, `linux/mutex.h`, and `scsi/scsi_cmnd.h`.
- Linux list, PCI, DMA, procfs, completion, and SCSI host types are referenced through included or transitive kernel headers.
- Firmware command constants and packed structure layout must match MegaRAID controller expectations.
- The prototypes at the end depend on implementations outside this header and outside this work item.

## Integration Points

- Integrates the legacy SCSI mid-layer queue, abort, reset, and biosparam hooks through the declared functions.
- Bridges Linux SCSI addressing to logical and physical MegaRAID targets via `adapter_t::logdrv_chan`, `mega_ch_class`, and command-building helpers.
- Exposes old and new user management ABIs through ioctl structures and command opcodes.
- Shares names and command values with the newer mailbox implementation, but the type names are legacy-specific and not interchangeable with `mega_common.h`/`mbox_defs.h`.

## Risks

- Many firmware-facing structures are `packed`; any field change or type-width mismatch can break the hardware ABI or 32/64-bit userspace compatibility.
- `adapter_t` mixes lifecycle, DMA, interrupt, ioctl, and feature state, increasing the risk of stale fields during error unwinding or reset.
- 64-bit addressing uses split mailbox fields and sentinel values such as `0xFFFFFFFF`; misuse can lead to incorrect DMA addresses.
- Several constants define fixed controller limits, including 40 logical drives, 64 scatter-gather entries, and 126 commands; unsupported firmware variants may need careful bounds handling.
- ioctl structures contain user pointers and architecture-dependent padding, so compatibility mistakes can become kernel/userspace ABI bugs.

## Test/Build Signals

- Build coverage comes from `CONFIG_MEGARAID_LEGACY`, although the listed `megaraid/Makefile` does not build the legacy object directly.
- Compiler warnings around packed structs, pointer casts, or `BITS_PER_LONG` branches are significant because this header defines ABI layouts.
- Runtime signals include successful controller probe, SCSI host scan, interrupt completion, `/proc` or ioctl query behavior, and reset/abort handling on firmware stalls.
- No standalone unit tests are implied by this header; meaningful validation requires compiling the legacy driver and exercising SCSI I/O plus management ioctls on compatible hardware or an equivalent test harness.
