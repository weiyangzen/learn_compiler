# Research: sources/linux/drivers/crypto/intel/qat/qat_c62x/adf_c62x_hw_data.c

## Purpose
This file fills `adf_hw_device_data` for the C62x PF. It interprets fuse and strap bits, sets resource counts, installs gen2 helper callbacks for interrupts, admin comms, PF/VF operations, CSR access, and device config, and exposes firmware names and family-specific topology rules. It additionally derives a small SKU classification from the engine count and exposes a larger thread-to-arbiter map for ten engines.

## Important APIs/Data Structures
Important structures are `adf_hw_device_class`, `adf_hw_device_data`, and the local thread-to-arbiter map. Key APIs are `get_accel_mask()`, `get_ae_mask()`, `get_sku()`, `measure_clock()`, `adf_init_hw_data_*()`, and the gen2 helper callbacks assigned into the hw-data table.

## Control Flow
The file does not run standalone; its main control flow is through `adf_init_hw_data_*()`, which populates the callback table before probe continues. Later runtime paths call back into the installed helpers for mask discovery, admin setup, IRQ handling, heartbeat clocking, reset policy, and PF/VF configuration.

## Dependencies
It depends on common admin, clock, heartbeat, and driver-core helpers plus the gen2 config, CSR, hw-data, and PF/VF helper layers.

## Integration Points
It is the translation layer between family-specific hardware facts and the generic common runtime that only understands the callback-oriented `adf_hw_device_data` contract.

## Risks
The biggest risks are incorrect fuse/strap interpretation and stale hard-coded arbiter knowledge. Those errors distort every downstream capability, queue, and firmware-loading decision.

## Test/Build Signals
Signals are successful callback-driven probe, sane mask/SKU values, and successful startup through the common layer. There are no local tests.
