# Research: sources/linux/drivers/s390/net/ism.h

## Purpose

`ism.h` defines the s390 ISM device command protocol, event queue formats, summary-bit area layout, device-private structure, and low-level inline helpers for zPCI command and data movement. It is the shared contract for `ism_drv.c` and the DIBS-facing ISM implementation.

## Important APIs and Data Structures

Important constants include ISM command codes, `ISM_NR_DMBS`, DMB bit offsets, and event type/code values. Command unions such as `ism_reg_sba`, `ism_reg_ieq`, `ism_read_gid`, `ism_qi`, `ism_query_rgid`, `ism_reg_dmb`, `ism_sig_ieq`, `ism_unreg_dmb`, and VLAN/simple command unions describe request/response layouts with explicit alignment.

Runtime structures include `struct ism_eq_header`, `struct ism_event`, `struct ism_eq`, `struct ism_sba`, and `struct ism_dev`. `struct ism_dev` ties together command locking, the DIBS device, PCI device, DMA-backed SBA and IEQ memory, the DMB allocation bitmap, and event queue index.

Inline helpers are `__ism_read_cmd()`, `__ism_write_cmd()`, and `__ism_move()`, plus the `ISM_CREATE_REQ()` macro for DMB move requests.

## Control Flow

The header does not implement high-level control flow. Its inline helpers issue zPCI load/store operations to command space or DMB move space. `ism_drv.c` builds command unions, writes requests with `__ism_write_cmd()`, reads responses with `__ism_read_cmd()`, and moves DMB data with `__ism_move()`.

## Dependencies

The file depends on Linux spinlock, types, PCI, and DIBS headers plus s390 `asm/pci_insn.h`. It assumes zPCI devices expose function handles usable through `ZPCI_CREATE_REQ()`, `__zpci_load()`, and `__zpci_store_block()`.

## Integration Points

`ism_drv.c` uses all command unions for device registration, DMB management, VLAN updates, event signaling, and data movement. The `struct ism_sba` and `struct ism_eq` layouts are shared with interrupt handling, where summary bits and event queue entries are consumed and translated to DIBS callbacks.

## Risks

These structures mirror hardware-visible layouts, so alignment, padding, and field sizes are critical. `ISM_DMB_BIT_OFFSET` intentionally skips the first bitmap word for alignment; DMB index handling must preserve that offset. Inline pointer arithmetic on `void *data` in command helpers depends on compiler/kernel conventions. Incorrect request length values can cause partial command writes or response reads.

## Test and Build Signals

Build signals include successful compilation on s390 with zPCI and DIBS headers. Runtime signals include successful SBA/IEQ registration, local GID reads, DMB registration/unregistration, interrupt delivery through the SBA/IEQ layouts, and correct DIBS data movement across page boundaries.
