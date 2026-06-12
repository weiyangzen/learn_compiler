# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_aux_regs.h

## Purpose
This header defines the PCIe auxiliary control block for Gaudi2. It exposes sideband knobs for BAR layout, PCIe capabilities mirrored into simple control bits, LTSSM and link-state control, FLR handling, DBI access gating, diagnostics, RAS status, and power-management state.

## Important APIs/Data Structures
Major register families include `SW_GENERAL_PURPOSE_*` scratch registers, `BAR*_START*` and `BAR*_LIMIT*` windows, enable bits such as `BUS_MASTER_EN` and `MEM_SPACE_EN`, capability-style knobs like `MAX_RD_REQ_SIZE`, `MAX_PAYLOAD_SIZE`, `EXT_TAG_EN`, link and interrupt controls like `LTSSM_EN`, `SYS_INTR`, `INT_DISABLE`, FLR control/status (`PF_FLR_*`, `FLR_*`), large `DIAG_STATUS_BUS_*` arrays, `CDM_RAS_DES_*` telemetry, and many PM registers such as `PM_CURR_STATE`, `PM_MASTER_STATE`, `APP_REQ_L1`, `PERST`, and `HOLD_PHY_RST`.

## Control Flow
Software can use this block to stage PCIe bring-up: define BAR apertures, enable bus mastering and memory space, release LTSSM, then observe link-up and PM state registers. Operational control includes FLR detection/acknowledgement, interrupt gating, DBI access mediation, diagnostics, and low-power entry/exit requests. The header itself has no logic, but the register names clearly map to a PCIe lifecycle.

## Dependencies
This block complements `pcie_dbi_regs.h`, which holds the detailed PCI configuration and internal controller registers, and `pcie_wrap_regs.h`, which manages wrapper-side interrupts, MSI-X gateways, and translation/termination behavior. It is also included from `gaudi2_regs.h`.

## Integration Points
PCIe initialization, reset recovery, BAR programming, FLR handling, diagnostics, and PM transitions all integrate through this header. It is the most obvious place for platform code that needs coarse PCIe controller management without directly editing DBI registers.

## Risks
The block controls externally visible PCIe behavior, so mistakes are high impact. Wrong BAR ranges can break host enumeration, wrong LTSSM or reset control can strand the link, and careless DBI gating or interrupt masking can hide faults. Several registers look like sideband mirrors of standardized PCIe behavior; software must keep them consistent with DBI programming.

## Test/Build Signals
Build signal is successful inclusion. Runtime signals include expected BAR apertures, `SMLH_LINK_UP`/`RDLH_LINK_UP` assertion during link training, correct FLR transitions, meaningful PM state reads, and stable diagnostic status buses during bring-up and error handling.
