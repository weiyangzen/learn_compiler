# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7996/npu.c

## Purpose

`npu.c` integrates MT7996-family WLAN DMA/RRO rings with an optional Airoha NPU offload engine. It programs NPU firmware with PCIe ring addresses, descriptor counts, token sizing, RX/TX descriptor bases, TX buffer spaces, event/tx-done routing, and IRQ enablement.

The file is compiled only when `CONFIG_MT7996_NPU` enables the prototypes declared in `mt7996.h`; otherwise callers receive no-op inline stubs.

## Important APIs/Data Structures

- Public APIs:
  - `mt7996_npu_rx_queues_init()` initializes mt76 NPU RX queues when an NPU is active.
  - `__mt7996_npu_hw_init()` programs an already-allocated NPU under the mt76 mutex.
  - `mt7996_npu_hw_init()` allocates coherent TX buffer spaces and calls the locked init path.
  - `mt7996_npu_hw_stop()` disables NPU TX/RX integration and waits for idle state.
- Variant setup helpers:
  - `mt7996_npu_txrx_offload_init()` handles MT7996 three-band/RRO/MSDU-page/IND paths.
  - `mt7992_npu_txrx_offload_init()` handles MT7992 two-band/rxdmad_c paths.
  - `mt7996_npu_rxd_init()` and `mt7992_npu_rxd_init()` fetch NPU RX descriptor bases and write them into mt76 queue registers.
- `dev->npu_txd_addr[]` stores coherent DMA addresses for per-band TX buffer space programming.
- All NPU command exchange uses `mt76_npu_send_msg()` and `mt76_npu_get_msg()` with `WLAN_FUNC_*` selectors.

## Control Flow

`mt7996_npu_hw_init()` first allocates coherent memory for sets of three TX buffer areas per offloaded band. The allocation size varies by chip and band. It then takes `dev->mt76.mutex` and calls `__mt7996_npu_hw_init()`.

`__mt7996_npu_hw_init()` checks whether `dev->mt76.mmio.npu` is present. If absent, it returns success. If present, it reads and logs the NPU firmware version, sets PCIe port type, programs TX/RX offload rings for the chip variant, sets token ID size, updates mt76 token start, initializes RX descriptor base registers, initializes TX descriptor base and buffer spaces, configures RX event routing, configures PCIe descriptor addresses, disables selected tx-done/ring CPU index paths, and enables NPU WLAN IRQs for `MT_RXQ_NPU0` and `MT_RXQ_NPU1`.

`mt7996_npu_rx_queues_init()` is separate and initializes the mt76 NPU RX queues only if `mt76_npu_device_active()` reports an active NPU.

`mt7996_npu_hw_stop()` takes the mt76 mutex, disables a TX/RX register path, polls NPU info until it becomes idle or times out, then disables another TX/RX register path. On timeout it logs `npu stop failed`.

## Dependencies

- Includes Linux kernel headers and `<linux/soc/airoha/airoha_offload.h>`.
- Depends on local `mt7996.h` for device state, queue IDs, ring sizes, variant helpers, and register constants.
- Depends on mt76 NPU helpers, mt76 MMIO queue structures, DMA coherent allocation, RCU dereference under mutex, and Airoha IRQ APIs.
- Depends on register/ring address macros such as `MT_RXQ_RING_BASE()`, `MT_TXQ_RING_BASE()`, `MT_RXQ_RRO_AP_RING_BASE`, `MT_RXQ_RRO_IND_RING_BASE`, `MT_RRO_ACK_SN_CTRL`, and HIF2 offsets.

## Integration Points

- `pci.c` calls `mt76_npu_init()` during primary PCI probe before device registration, establishing the optional NPU object used here.
- DMA/register setup must already have valid queue objects and MMIO physical base addresses before descriptor bases are programmed.
- `mmio.c` knows how to re-enable NPU IRQs in `mt7996_rx_poll_complete()` for `MT_RXQ_NPU0` and `MT_RXQ_NPU1`.
- `mt7996.h` provides no-op stubs for non-NPU builds, letting the rest of the driver call NPU hooks unconditionally.

## Risks

- Ring IDs passed to `mt76_npu_send_msg()`/`get_msg()` are numeric firmware ABI values. Wrong IDs can point the NPU at the wrong WLAN ring.
- MT7996 and MT7992 paths differ in ring layout. Incorrect variant checks can corrupt descriptor base programming.
- `dev->npu_txd_addr[]` allocation size depends on chip and band; under-allocation would expose DMA memory corruption risk.
- Descriptor base writes directly modify mt76 queue registers with NPU-provided addresses, so NPU firmware correctness is trusted.
- Initialization ordering is important: queue registers, MMIO physical address, and NPU object must be ready before hardware init.
- Stop path has a bounded poll loop; if the NPU does not report idle, the driver logs an error but hardware state may remain partially enabled.

## Test/Build Signals

- Build must cover `CONFIG_MT7996_NPU=y` for real code and `CONFIG_MT7996_NPU=n` for inline stubs in `mt7996.h`.
- Runtime init should log an NPU version and produce no `failed setting/retrieving NPU...` warnings.
- Queue validation should confirm NPU RX queues initialize, NPU IRQs fire and are re-enabled after polling, and descriptor base registers contain expected NPU-provided values.
- Variant tests should cover MT7996 and MT7992, with and without `dev->hif2`.
- Stop tests should verify idle polling succeeds and timeout handling reports `npu stop failed` without deadlocking the mt76 mutex.
