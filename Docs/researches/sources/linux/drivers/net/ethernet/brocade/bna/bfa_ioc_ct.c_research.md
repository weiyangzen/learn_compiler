# Research: sources/linux/drivers/net/ethernet/brocade/bna/bfa_ioc_ct.c

## Purpose

`bfa_ioc_ct.c` supplies the CT and CT2 ASIC-specific hardware interface used by the Brocade/QLogic network IOC layer. It maps generic IOC operations onto concrete register layouts, firmware ownership counters, mailbox locations, interrupt mode bits, synchronized failure handling, and PLL/NFC initialization sequences for CT-family adapters.

## Important APIs/Data Structures

The exported entry points are `bfa_nw_ioc_set_ct_hwif()`, `bfa_nw_ioc_set_ct2_hwif()`, and `bfa_nw_ioc_ct2_poweron()`. The first two install `struct bfa_ioc_hwif` vtables (`nw_hwif_ct`, `nw_hwif_ct2`) with function pointers for PLL init, firmware lock/unlock, register init, port mapping, fail notification, ownership reset, sync operations, and firmware state access. CT uses register lookup tables `ct_fnreg`, `ct_p0reg`, and `ct_p1reg`; CT2 uses `ct2_reg`. Synchronization state is encoded in `ioc_fail_sync`, with low bits as acknowledged functions and high bits as required functions via `BFA_IOC_SYNC_REQD_SH`.

## Control Flow

Attach-time code selects the CT or CT2 hardware interface, then generic IOC code calls the vtable. Register init computes BAR0-relative pointers for host/LPU mailbox registers, firmware state, heartbeat, halt, PSS, semaphore, usage, fail-sync, and SRAM page registers. Firmware locking checks whether the driver image is BIOS/flash based, serializes on the usage semaphore, validates running firmware compatibility, and increments the use count. Failure notification asserts halt bits for both LPUs. Sync start/join/leave/ack/complete coordinate multi-function failover by updating `ioc_fail_sync`. PLL init performs reset, clock, interrupt mask/clear, memory init, and CT2 NFC-specific paths.

## Dependencies

This file depends on register and bit definitions from `bfi_reg.h`, IOC states and firmware headers from `bfi.h`, and BFA IOC abstractions declared outside this subset through `bfa_ioc.h` and `cna.h`. It uses Linux MMIO helpers (`readl`, `writel`, `udelay`) and `BUG_ON`.

## Integration Points

`bna_enet.c` initializes IOCETH through `bfa_nw_ioc_attach()`/`bfa_nw_ioc_pci_init()`, which ultimately relies on this file's hardware interface to bring up CT/CT2 firmware and mailbox transport. `bna_hw_defs.h` and `bfi_reg.h` must agree with the register addresses used here. `bfi.h` firmware states are written into shared state registers and interpreted by the generic IOC layer.

## Risks

The code is tightly coupled to hardware register contracts. Incorrect port/function mapping can point the IOC at the wrong mailbox or halt register. Firmware usage count handling can strand shared firmware if lock/unlock paths become unbalanced. Sync bit manipulation is race-sensitive across PCI functions. CT2 PLL/NFC paths use polling plus `BUG_ON`, so unexpected hardware status can panic the kernel instead of failing gracefully.

## Test/Build Signals

Build signals include successful compilation against the CT/CT2 register macros and IOC vtable shape. Runtime signals are IOC enable success, heartbeat progress, mailbox interrupt delivery, correct port id selection, and absence of fail-sync or firmware version mismatch loops. Hardware validation should cover CT and CT2 devices, multi-function concurrent load/unload, firmware mismatch, heartbeat failure, and CT2 power-on/PLL paths.
