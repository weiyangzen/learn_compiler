# Research: sources/linux/drivers/gpu/drm/xe/regs/xe_pmt.h

## Purpose
This header defines BMG PMT discovery and telemetry offsets for package/card energy, module residency states, and PCIe link residency counters.

## Important APIs/Data Structures
It exports `BMG_DISCOVERY_OFFSET`, `PUNIT_TELEMETRY_GUID`, `BMG_ENERGY_STATUS_PMT_OFFSET`, energy masks `ENERGY_PKG` and `ENERGY_CARD`, telemetry base `BMG_TELEMETRY_OFFSET`, G-state residency offsets, and PCIe link L0/L1/L1.2 residency offsets.

## Control Flow
There are no functions. PMT telemetry readers combine the base offsets and counter offsets to discover and read telemetry blocks.

## Dependencies
It includes `xe_regs.h` for `SOC_BASE` and `XE_REG`.

## Integration Points
The file integrates with PMT discovery/telemetry code, power monitoring, residency accounting, and PCIe link residency reporting for BMG.

## Risks
The file uses fixed offsets into BMG telemetry space; incorrect platform gating would read unrelated SoC memory. Energy fields are 64-bit mask partitions and require callers to handle wraparound.

## Test/Build Signals
Build coverage validates the header chain. Runtime signals are valid PMT GUID discovery and plausible energy/residency counters.
