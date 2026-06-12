# Research: sources/linux/drivers/net/fddi/skfp/h/targethw.h

## Purpose

`targethw.h` defines the SKFP hardware-private state that is stored inside the main SMT context. It selects the correct hardware register headers, sets PCI watermarks, defines the hardware pointer type, and declares `struct s_smt_hw`, the central per-adapter hardware state used by the MAC, timer, and board support layers.

## Important APIs/Data Structures

The key structure is `struct s_smt_hw`. Important fields include:

- `iop`, the I/O or memory-mapped register base used through `ADDR(...)`.
- `dma`, `irq`, and `eprom`, which capture board resource configuration.
- PCI-only fields such as `slot`, `max_slots`, `wdog_used`, `pci_handle`, `is_imask`, `phys_mem_addr`, `hw_state`, and `hw_is_64bit`.
- Hardware timer fields `t_start`, `t_stop`, and `timer_activ`, used by `hwt.c`.
- FDDI addresses `fddi_home_addr`, `fddi_canon_addr`, and `fddi_phys_addr`.
- MAC parameters and counters in `mac_pa` and `mac_ct`.
- `mac_ring_is_up`, used by transmit code to suppress LAN transmission when the ring is down.
- `struct s_smt_fp fp`, the FORMAC+/BMU queue and descriptor state consumed heavily by `hwmtm.c`.

The file also defines `STARTED` and `STOPPED` for hardware state checks, plus PCI constants `RX_WATERMARK`, `TX_WATERMARK`, `SK_ML_ID_1`, and `SK_ML_ID_2`.

When `MULT_OEM` is enabled, `struct s_oem_ids` models OEM identifier records with status, mark, ID, and optional PCI subsystem ID bytes.

## Control Flow

This header has no executable control flow, but it strongly constrains control flow in consumers:

- `hwmtm.c` checks `smc->hw.hw_state` before repairing or clearing descriptor rings.
- `hwt.c` stores timer state in `smc->hw.t_start`, `smc->hw.t_stop`, and `smc->hw.timer_activ`.
- Transmit paths in `hwmtm.c` check `smc->hw.mac_ring_is_up` to decide whether to send frames to the LAN or mark them as ring-down.
- Address filtering in `hwmtm.c` compares received frames against `fddi_home_addr` or `fddi_canon_addr`, depending on compile-time address mode.

## Dependencies

The file includes `skfbi.h` and either `fplus.h` or `fplustm.h` depending on `TAG_MODE`. Those headers supply board and FORMAC+ structures, including `struct s_smt_fp`, `struct mac_parameter`, and `struct mac_counter`.

It depends on compile-time symbols including `PCI`, `TAG_MODE`, `SYNC`, and `MULT_OEM`. It also assumes FDDI address and SKFP integer aliases are available from earlier included headers.

## Integration Points

`struct s_smt_hw` is embedded in `struct s_smc` and is used across this work item:

- `hwt.c` owns the timer fields.
- `hwmtm.c` owns descriptor ring setup, queue accounting, and MAC address checks through `hw.fp` and address fields.
- `pcmplc.c` indirectly relies on the same hardware I/O base through PLC register access macros.
- `targetos.h` uses the `iop` field through the `ADDR(a)` macro.

The `STARTED` and `STOPPED` constants are a safety contract between the OS-specific stop/start code and hardware-module cleanup routines.

## Risks

The largest risk is structure layout compatibility. Many source files access `smc->hw` fields directly, so moving or changing fields can break ABI assumptions with generated or externally compiled code. PCI-only fields also mean that configuration-dependent builds can expose different layouts.

`HW_PTR` is `void __iomem *`, which should remain distinct from normal memory pointers. Treating it as a normal pointer or doing unreviewed arithmetic outside the `ADDR` macro can cause sparse warnings or invalid MMIO access.

`hw_state` must accurately reflect stopped versus running hardware. `hwmtm.c` panics if queue clear/repair functions are called while not stopped, because descriptor ownership could still belong to the adapter.

## Test/Build Signals

Build signals include successful compilation with the active `PCI` and `TAG_MODE` settings and no missing type errors for `struct s_smt_fp`, `struct mac_parameter`, or `struct fddi_addr`.

Runtime signals include correct I/O base setup, stable hardware timer reads, clean descriptor ring initialization, and no `HWM_E0011`, `HWM_E0012`, or `HWM_E0013` panics during stop/reset paths.
