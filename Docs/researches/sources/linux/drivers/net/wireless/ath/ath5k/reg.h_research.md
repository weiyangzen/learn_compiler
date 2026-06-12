# Research: sources/linux/drivers/net/wireless/ath/ath5k/reg.h

## Purpose

`reg.h` is the ath5k hardware register map for Atheros 5210/5211/5212-era MAC, QCU/DCU, PCU, PHY, RF, sleep, interrupt, key cache, timing, power, and WiSoC platform registers. It provides register addresses, bit masks, shift values, register-array address macros, and chip-generation aliases used by implementation files such as `phy.c` and `qcu.c`.

The header is not executable logic, but it defines the contract between ath5k C code and the device. Correctness of queue setup, PHY initialization, calibration, interrupts, DMA, beaconing, antenna control, and transmit power depends on these constants matching hardware layout.

## Important APIs/Data Structures

This file exposes macro families rather than functions or structs.

Core register access helpers and derived-address macros include:

- `AR5K_REG_READ`, `AR5K_REG_WRITE`, and queue/global QCU helper macros that describe how queue bits are selected.
- `AR5K_QUEUE_REG(_r, _q)` for per-queue register offsets.
- `AR5K_QUEUE_TXDP`, `AR5K_QUEUE_CBRCFG`, `AR5K_QUEUE_RDYTIMECFG`, `AR5K_QUEUE_MISC`, and `AR5K_QUEUE_STATUS` for QCU register arrays.
- `AR5K_QUEUE_QCUMASK`, `AR5K_QUEUE_DFS_LOCAL_IFS`, `AR5K_QUEUE_DFS_RETRY_LIMIT`, `AR5K_QUEUE_DFS_CHANNEL_TIME`, `AR5K_QUEUE_DFS_MISC`, and `AR5K_QUEUE_DCU_SEQNUM` for DCU register arrays.
- `AR5K_PHY(_n)` for indexed PHY registers under `AR5K_PHY_BASE`.
- Table-address macros such as `AR5K_BB_GAIN(_n)`, `AR5K_RF_GAIN(_n)`, `AR5K_PHY_PCDAC_TXPOWER(_n)`, `AR5K_PHY_PDADC_TXPOWER(_n)`, `AR5K_RATE_DUR(_n)`, and `AR5K_RATE2DB(_n)`.

Major register groups:

- MAC DMA and control: TX/RX descriptor pointers, `AR5K_CR`, `AR5K_CFG`, TX/RX config, MIB control, timeout counters, reset/sleep/PCI config.
- Interrupts: primary/legacy ISR and IMR, secondary SISR/SIMR registers, shadow read-and-clear registers, and per-queue interrupt fields.
- QCU/DCU: transmit enable/disable, CBR, ready-time, one-shot, misc/status, retry limits, local/global IFS, channel time, frame sequence, and DCU filters.
- PCU/MAC protocol: STA/BSS identity, beacon/timer/TSF handling, key cache sizing, ACK/RTS timing, QoS, XR, PHY error filters, rate-duration tables.
- PHY/RF: PHY activation, AGC, noise floor, IQ correction, PLL, RF buffer controls, antenna control, PAPD probe, rate power, radar, spur mitigation, gain tables, RSSI, RF bus grant, PHY mode, CCK controls, TPC/PDADC tables.
- WiSoC platform registers: AR5312 and AR2315 reset/enable/byteswap controls.

The file encodes chip-specific aliases where the same address or bit has different meaning on AR5210 versus AR5211/5212, for example ISR/PISR, IMR/PIMR, beacon control versus RTS duration, and no-QCU retry limits versus DCU retry limits.

## Control Flow

There is no runtime control flow in this header. Its practical control flow is compile-time selection through macros and caller-side conditionals.

Drivers include this file and choose register constants based on `ah->ah_version`, `ah->ah_radio`, `ah->ah_mac_srev`, channel mode, or queue ID. For example, `qcu.c` uses the QCU/DCU macro families only on AR5211+ and no-QCU constants on AR5210. `phy.c` uses PHY/RF macros to set channel, AGC, noise floor, IQ correction, RF banks, antenna mode, spur filters, and power tables.

Some macros contain conditional expressions depending on an in-scope `ah`, such as PLL and frame-control aliases. These are convenient but require callers to use them only in contexts where `ah` exists and is the correct hardware instance.

## Dependencies

`reg.h` depends on consistent register-helper definitions available from the broader ath5k codebase, such as field set/mask helpers and raw register read/write macros. Within the listed files, its constants are consumed directly by both `phy.c` and `qcu.c`.

The header relies on hardware naming and layout conventions: addresses are fixed MMIO offsets, masks encode field width and placement, and `_S` macros provide shifts for field helpers. Some groups also encode documented or reverse-engineered hardware behavior in comments, such as QCU/DCU topology, interrupt register relationships, PHY noise-floor units, power-table layout, and antenna/spur/TPC controls.

## Integration Points

`qcu.c` integrates with the QCU/DCU and interrupt-mask portions of this header. Queue reset writes local IFS, retry, channel-time, misc, CBR, ready-time, SIMR, TXNOFRM, and QCU mask registers defined here.

`phy.c` integrates with the PHY/RF portions. It writes `AR5K_PHY_ACT`, `AR5K_PHY_AGCCTL`, `AR5K_PHY_NF`, `AR5K_PHY_IQ`, `AR5K_PHY_TIMING_*`, `AR5K_RF_BUFFER*`, `AR5K_PHY_ANT_*`, `AR5K_PHY_TXPOWER_RATE*`, `AR5K_PHY_PCDAC_TXPOWER`, `AR5K_PHY_PDADC_TXPOWER`, `AR5K_PHY_TPC_RG*`, and related masks from this header.

Other ath5k units, not researched here, would use the DMA, PCU, key cache, beacon, sleep, GPIO, and MIB sections. The header therefore acts as a shared hardware ABI for all ath5k subsystems.

## Risks

The largest risk is silent hardware misprogramming. A wrong address, mask, or shift may compile cleanly but alter unrelated fields or registers. This can break only specific chip revisions, queue IDs, bands, or calibration modes.

Several addresses and fields are overloaded by chip generation. Constants for AR5210 frequently share addresses with AR5211+ registers but represent different hardware blocks. Callers must preserve version checks when selecting these constants.

Some macros depend on an `ah` variable in caller scope. Moving them into contexts without `ah`, or with a differently named hardware pointer, will fail at compile time or encourage unsafe rewrites.

Comments mark many fields as uncertain, reverse-engineered, or inferred. These should be treated as hardware-sensitive, especially PHY/RF buffer controls, spur mitigation, radar, TPC, XR, antenna diversity, and sleep behavior.

Register-array macros assume queue/table indexes are valid. Callers need separate bounds checks; the macros themselves do not prevent addressing invalid queue or table slots.

## Test/Build Signals

Build signal is broad ath5k compilation without macro expansion errors, duplicate/undefined constants, or type issues from conditional macros. Because this header is heavily macro-based, even small edits should be compiled through files that exercise MAC, QCU/DCU, and PHY sections.

Runtime signal comes indirectly through consumers: queue initialization and interrupts in `qcu.c`, PHY initialization and calibration in `phy.c`, and other driver subsystems using DMA/PCU/beacon/key-cache definitions. Hardware smoke tests should include AR5210 and AR5211+ paths to catch overloaded-register mistakes.

Targeted validation should inspect register writes during queue reset, PHY init, noise-floor/IQ calibration, antenna switching, spur mitigation, and transmit-power table programming. Compile-only testing is insufficient because most constants are semantically validated only by device behavior.
