# Research: sources/linux/drivers/cxl/pmu.h

## Purpose

This header defines the minimal public interface for CXL PMU objects exposed from the PCI driver to the PMU support code. It identifies the PMU type, register map size, runtime object shape, and the devm constructor used by transport code.

## Important APIs/Data Structures

- `enum cxl_pmu_type` currently names `CXL_PMU_MEMDEV`.
- `struct cxl_pmu` stores the device object, mapped MMIO base, association id, index, and PMU type.
- `CXL_PMU_REGMAP_SIZE` records the expected register-space size from the CXL 3.0 CPMU specification.
- `devm_cxl_pmu_add()` is the exported constructor used by `pci.c`.

## Control Flow

The header itself has no executable logic. In practice, `pci.c` discovers PMU register blocks, maps them, and calls `devm_cxl_pmu_add()` once per PMU instance so the PMU subsystem can publish performance-monitoring devices associated with a memdev.

## Dependencies

- Generic device-core types.
- Opaque `struct cxl_pmu_regs` definitions supplied by the implementation side.

## Integration Points

- `drivers/cxl/pci.c` is the direct consumer of this header.
- `drivers/cxl/core/pmu.c` is the expected implementation partner for the constructor and PMU behavior.

## Risks

- PMU indexing and association ids must stay aligned with the discovered register blocks; otherwise metrics can be attached to the wrong device instance.
- The register-map size is specification-derived, so drift here would break mapping or field decoding in PMU code.

## Test/Build Signals

- Build signal: PCI transport and PMU implementation compile against the same `struct cxl_pmu` and constructor signature.
- Runtime signal: successful PMU enumeration from `pci.c` and visible per-memdev PMU instances validate this contract.

