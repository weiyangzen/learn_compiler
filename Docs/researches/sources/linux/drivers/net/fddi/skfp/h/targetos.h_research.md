# Research: sources/linux/drivers/net/fddi/skfp/h/targetos.h

## Purpose

`targetos.h` adapts the portable SKFP SMT/hardware module to Linux. It pulls in Linux I/O, netdevice, FDDI, skb, PCI, and ioctl definitions; defines adapter IDs and driver constants; maps hardware register addresses through `ADDR(a)`; and declares the per-adapter OS-private state `struct s_smt_os`.

## Important APIs/Data Structures

Important constants include:

- `PCI_VENDOR_ID_SK` and `PCI_DEVICE_ID_SK_FP` for SysKonnect FDDI PCI identification.
- FDDI header/source-routing constants such as `FDDI_MAC_HDR_LEN`, `FDDI_RII`, `FDDI_RCF_DIR_BIT`, `FDDI_RCF_LEN_MASK`, and RCF frame-size flags.
- `SMT_PAGESIZE`, `TICKS_PER_SECOND`, `SMC_VERSION`, `FP_IO_LEN`, `MAX_TX_QUEUE_LEN`, `MAX_FRAME_SIZE`, `RX_LOW_WATERMARK`, and `TX_LOW_WATERMARK`.
- `SKFPIOCTL`, `SKFP_GET_STATS`, and `SKFP_CLR_STATS`.

The key macro is `ADDR(a)`. With `MEM_MAPPED_IO`, it returns `smc->hw.iop + a`; otherwise it updates the register address pointer `B0_RAP` for high register banks before returning an I/O address.

`struct s_skfp_ioctl` is the private ioctl payload containing a command, buffer length, and user pointer.

`struct s_smt_os`, aliased as `skfddi_priv`, is the Linux private driver state. It stores:

- `struct net_device *dev` and `next_module`.
- Bus and PCI data, including `bus_type`, embedded `struct pci_dev pdev`, and `base_addr`.
- Factory MAC address, shared memory address/size/DMA handle, and local receive fallback buffer.
- Send queue state via `QueueSkb` and `struct sk_buff_head SendSkbQueue`.
- Driver reset and maximum frame size state.
- `struct fddi_statistics MacStat`.
- `struct hw_modul hwm`, the OS-visible hardware module state used heavily by `hwmtm.c`.
- `spinlock_t DriverLock` for SMP coordination.

## Control Flow

This header does not execute, but its definitions affect several runtime paths:

- Every register access in `hwt.c`, `hwmtm.c`, and `pcmplc.c` goes through `ADDR(...)`, directly affecting whether MMIO or indexed I/O is used.
- The HWM receive and transmit paths use `SMT_PAGESIZE` for page-fragment splitting and `MAX_FRAME_SIZE` for buffer sizing.
- OS ioctl code outside this work item consumes `s_skfp_ioctl` and the `SKFP_*` commands to expose statistics.
- `skfddi_priv` carries the hardware module queues and buffers that `hwmtm.c` initializes, fills, drains, and clears.

## Dependencies

This file depends on Linux kernel headers:

- `<asm/io.h>` for `ioread*`/`iowrite*` accessors through `types.h`.
- `<linux/netdevice.h>`, `<linux/fddidevice.h>`, `<linux/skbuff.h>`, `<linux/pci.h>`, and `<linux/sockios.h>`.

It includes `hwmtm.h`, which defines `struct hw_modul` and hardware-module interfaces. It also relies on register macros such as `B0_RAP` from board-level headers and on `smc->hw.iop` from `targethw.h`.

## Integration Points

The direct integration point is `struct s_smt_os`, normally embedded in `struct s_smc` as `smc->os`. In this work item:

- `hwmtm.c` uses `smc->os.hwm` fields for descriptor memory, mbuf pools, queued receive/transmit pipes, receive mode flags, ISR state, and temporary transmit/receive buffers.
- `hwt.c`, `hwmtm.c`, and `pcmplc.c` use `ADDR(...)` before `inpw`, `outpw`, `inpd`, and `outpd`.
- `types.h` provides the low-level I/O function mappings used with addresses from this file.

## Risks

`ADDR(a)` is subtle in indexed I/O mode because it performs a side-effecting `outp` to `B0_RAP` when the target address crosses a bank boundary. Reordering or caching address calculations could break register selection.

The file defines `u8`, `u16`, and `u32` as macros even though Linux already provides these names as typedefs. That is legacy code and can be fragile if include order changes.

`struct s_smt_os` embeds `struct pci_dev` rather than storing only a pointer. Modern kernel driver style usually uses `struct pci_dev *`; changing it without reviewing all consumers would be risky.

User pointers in `s_skfp_ioctl` require normal Linux `copy_from_user`/`copy_to_user` handling in ioctl consumers. This header only declares the ABI.

## Test/Build Signals

Build validation should catch include-order problems, duplicate type definitions, and missing register macros used by `ADDR`. Sparse or compiler annotations should flag misuse of `void __iomem *`.

Runtime signals include successful adapter probe, correct register reads in both MMIO and non-MMIO configurations, stable private ioctl behavior, no shared-memory allocation failures, and correct queue operation through `smc->os.hwm`.
