# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_axuser_regs.h

## Purpose
Declares the AXUSER-sideband register addresses for the TPC0 configuration path. The naming shows that this bank controls transaction identity, MMU bypass, ordering and snoop hints, QoS, coordination tags, and override payloads for high-bandwidth and low-bandwidth traffic.

## Important APIs/Data Structures
The API is the `mmDCORE0_TPC0_CFG_AXUSER_*` address family. The implicit data structure is a sideband attribute record spanning ASID, ordering flags, QoS, HB/LB coordination fields, and explicit override words. The header exports 19 address macros over the range `0x400BE00`-`0x400BE4C`; representative entries are `mmDCORE0_TPC0_CFG_AXUSER_HB_ASID`, `mmDCORE0_TPC0_CFG_AXUSER_HB_MMU_BP`, `mmDCORE0_TPC0_CFG_AXUSER_HB_STRONG_ORDER`, `mmDCORE0_TPC0_CFG_AXUSER_HB_NO_SNOOP`, `mmDCORE0_TPC0_CFG_AXUSER_HB_WR_REDUCTION`, `mmDCORE0_TPC0_CFG_AXUSER_HB_RD_ATOMIC`.

## Control Flow
Software would program these attributes before issuing configuration-path traffic: set identity and memory-ordering behavior, optionally install override values, then let downstream transactions consume the staged sideband state.

## Dependencies
Depends on MMIO read/write helpers and on external knowledge of AXUSER field meaning. The header itself is standalone and contributes address constants only.

## Integration Points
Integrates with the TPC0 configuration subsystem and with any shared helper that needs to program AXUSER attributes for Gaudi2 engines.

## Risks
Incorrect programming can cause subtle privilege, ordering, or coherency failures instead of obvious compile-time errors. The parallel HB and LB namespaces also make it easy to update the wrong lane.

## Test/Build Signals
Build signal is limited to successful inclusion. Runtime validation is mainly indirect: changes in request metadata, fault behavior, or debug traces after the sideband bank is programmed.
