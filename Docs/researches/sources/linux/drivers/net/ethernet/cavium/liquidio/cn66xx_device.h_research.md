# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/cn66xx_device.h

## Purpose
This header declares the CN6XXX LiquidIO chip state, PCIe MPS/MRRS enums, shared CN6XXX hardware operations, CN66XX setup entry point, and CN6XXX configuration validator.

## Important APIs/Data Structures
- `struct octeon_cn6xxx` holds interrupt summary/enable register pointers, interrupt mask, active config, and a spinlock for DROQ interrupt enable access.
- `enum octeon_pcie_mps` and `enum octeon_pcie_mrrs` encode default and explicit PCIe payload/read-request sizes.
- Declarations cover reset, error reporting, PCIe tuning, global input/output setup, IQ/OQ setup, queue enable/disable, interrupt processing, BAR1 index management, read-index updates, interrupt enable/disable, register-address setup, clock/tick helpers, CN66XX setup, and config validation.

## Control Flow
- The header itself has no runtime control flow.
- At runtime, CN66XX and CN68XX setup code use `struct octeon_cn6xxx` and install the declared helpers into `octeon_device->fn_list`.

## Dependencies
- Requires including translation units to provide `struct octeon_device`, `struct octeon_config`, `struct octeon_instr_queue`, and `struct octeon_reg_list`.
- Used with register definitions from `cn66xx_regs.h` in implementation files.

## Integration Points
- `cn66xx_device.c` implements the declared shared CN6XXX and CN66XX functions.
- `cn68xx_device.c` includes this header to reuse common CN6XXX logic while overriding CN68XX-specific reset and packet-control setup.

## Risks
- The header presents CN6XXX helpers as common to CN66XX/CN68XX; callers must understand which helpers are safe for both and which setup entry points are chip-specific.
- PCIe MPS/MRRS enum values are written into hardware fields, so values must stay aligned with the register encoding.

## Test/Build Signals
- Build CN66XX and CN68XX LiquidIO paths together to verify shared declarations and exported symbols match implementations.
- Config-validation callers should see compile-time type coverage for queue and config structures.
