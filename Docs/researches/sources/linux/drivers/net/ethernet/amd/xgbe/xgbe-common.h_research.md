# Research: sources/linux/drivers/net/ethernet/amd/xgbe/xgbe-common.h

## Purpose

This header is the AMD XGBE register and descriptor vocabulary used by the driver. It defines hardware register offsets, field positions, symbolic field values, descriptor bit layouts, MDIO/vendor register constants, and the typed access macros used by the C files to read and modify MAC, DMA, MTL, XPCS, SerDes, XP, and I2C register spaces.

## Important APIs/Data Structures

- Register offset families include DMA global registers, DMA channel registers, MAC registers, MMC counters, MTL global/queue/traffic-class registers, PCS window registers, SerDes integration/RxTx registers, XP property/ECC/control registers, and DesignWare I2C controller registers.
- Field definitions follow the `<register>_<field>_INDEX` and `<register>_<field>_WIDTH` convention. Accessors such as `XGMAC_IOWRITE_BITS()` depend on this naming contract to synthesize masks at compile time.
- Generic bit helpers `GET_BITS`, `SET_BITS`, `GET_BITS_LE`, and `SET_BITS_LE` are the foundation for host-endian register values and little-endian descriptor words.
- Access macro families provide the driver-facing API: `XGMAC_*` for MAC/global MMIO, `XGMAC_MTL_*` for MTL queue/class MMIO, `XGMAC_DMA_*` for per-channel DMA MMIO, `XPCS*`/`XMDIO_*` for PCS/MDIO access, `XSIR*` and `XRXTX_*` for SerDes, `XP_*` for MAC property/control registers, and `XI2C_*` for I2C controller registers.
- Descriptor/packet definitions describe RX status bits, TX context descriptors, TX normal descriptors, VLAN insertion values, VXLAN packet markers, RSS type values, checksum attributes, timestamp/context flags, and ownership bits.

## Control Flow

- This file has no runtime control flow of its own. Its macros are expanded by implementation files when configuring hardware, parsing descriptors, handling interrupts, and programming offloads.
- Field access follows a read-modify-write pattern for most `*_IOWRITE_BITS()` macros: read the register, replace one field, and write the full register back.
- Descriptor access uses little-endian helper variants so TX/RX ring code can update descriptor fields in DMA-visible memory while preserving hardware byte order.
- MDIO helper macros wrap `pdata->hw_if.read_mmd_regs` and `write_mmd_regs`, so the same call site can reach XPCS registers regardless of whether the platform uses v1, v2, or v3 access plumbing.

## Dependencies

- The header expects Linux kernel MMIO primitives such as `ioread32`, `iowrite32`, `ioread16`, and `iowrite16`, endian conversion helpers, and bit helpers such as `BIT`.
- It depends on `struct xgbe_prv_data` and `struct xgbe_channel` members defined in `xgbe.h`, including register bases such as `xgmac_regs`, `xpcs_regs`, `sir0_regs`, `sir1_regs`, `rxtx_regs`, `xprop_regs`, and `xi2c_regs`.
- Descriptor definitions are consumed by the ring structures and packet metadata in `xgbe.h`, while MDIO constants align with Linux MDIO definitions and add vendor-specific fallbacks when the core headers do not define them.
- The XP/SMN and XPCS constants are used by platform-specific access logic in the implementation files, including the SMN-backed v3 XPCS path.

## Integration Points

- `xgbe-dev.c` is the primary consumer: it programs queues, DMA, flow control, RSS, VLAN, VXLAN, MMC, XPCS, MDIO, GPIO, ECC, and descriptor fields through these macros.
- `xgbe-drv.c` uses interrupt status bits, ECC bits, feature registers, and descriptor status helpers indirectly through the hardware interface.
- `xgbe-desc.c` and the NAPI RX/TX paths rely on descriptor bit definitions to coordinate ownership, context descriptors, VLAN tags, checksums, RSS hashes, timestamp context descriptors, and Tx completion.
- `xgbe-debugfs.c` exposes manual access to several register spaces using the register-space macros, making this header part of the driver debugging ABI.

## Risks

- Field naming is a compile-time contract. A typo or inconsistent `_INDEX`/`_WIDTH` pair can silently target the wrong hardware bits wherever `*_BITS()` macros are used.
- Read-modify-write helpers are not inherently locked. Callers must provide locking where registers can be updated concurrently by interrupts, workqueues, NAPI, or other control paths.
- `SET_BITS` uses `0x1 << width`; very wide fields would overflow if used outside the intended field widths.
- Register space macros assume valid MMIO base pointers. Optional blocks such as XP and I2C must only be accessed when corresponding `pdata` pointers and hardware support are present.
- Descriptor endian helpers must be used consistently. Mixing host-endian and little-endian helpers on DMA descriptors would break ownership/status interpretation.

## Test/Build Signals

- Build signal: any renamed or missing field macro causes immediate compile failures at the many `XGMAC_*_BITS` call sites.
- Hardware probe signal: `xgbe_get_all_hw_features()` decodes `MAC_HWF*` fields from this header; sane queue, FIFO, TC, RSS, timestamp, and offload values indicate the field definitions match hardware.
- Runtime signal: successful open/start means DMA, MTL, MAC, descriptor, interrupt, and MMC constants are coherent enough for initialization.
- Debug signal: debugfs register reads/writes exercising XGMAC, XPCS, XP, and XI2C paths can confirm the address-space macros target the intended blocks.
