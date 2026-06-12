# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_qm_axuser_nonsecured_regs.h

## Purpose
Declares the non-secured AXUSER register bank for the TPC0 queue manager. The names mirror other Gaudi2 AXUSER banks but attach the attributes specifically to QM traffic in a non-secure domain.

## Important APIs/Data Structures
The API consists of `mmDCORE0_TPC0_QM_AXUSER_NONSECURED_*` addresses. Together they define a sideband record with ASID, MMU bypass, ordering, snoop, QoS, coordination, and override state. The header exports 19 address macros over the range `0x400AB80`-`0x400ABCC`; representative entries are `mmDCORE0_TPC0_QM_AXUSER_NONSECURED_HB_ASID`, `mmDCORE0_TPC0_QM_AXUSER_NONSECURED_HB_MMU_BP`, `mmDCORE0_TPC0_QM_AXUSER_NONSECURED_HB_STRONG_ORDER`, `mmDCORE0_TPC0_QM_AXUSER_NONSECURED_HB_NO_SNOOP`, `mmDCORE0_TPC0_QM_AXUSER_NONSECURED_HB_WR_REDUCTION`, `mmDCORE0_TPC0_QM_AXUSER_NONSECURED_HB_RD_ATOMIC`.

## Control Flow
Software would stage these attributes before issuing QM transactions that need a particular bus-visible identity or ordering behavior.

## Dependencies
Depends on QM-side MMIO code and on broader privilege-domain policy that decides when this non-secure bank should be used.

## Integration Points
Integrates with bus-attribute programming for TPC0 QM activity and likely shares helper logic with other AXUSER banks in the Gaudi2 tree.

## Risks
Privilege-domain confusion is the main risk here. Using the non-secure bank when secure attributes are expected can create subtle isolation or ordering bugs.

## Test/Build Signals
Build signal is negligible. Runtime behavior of QM-issued traffic is the real validator.
