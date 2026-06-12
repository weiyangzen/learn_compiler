# Research: sources/linux/drivers/crypto/intel/qat/qat_c3xxxvf/adf_c3xxxvf_hw_data.c

## Purpose
This file fills `adf_hw_device_data` for the C3xxx VF path. It models a fixed VF topology, replaces most PF-only operations with no-ops or PF/VF notifications, and still reuses the generic gen2 CSR, ring, and compression helper layers so the common runtime can operate on the VF.

## Important APIs/Data Structures
Important structures are `adf_hw_device_class` and `adf_hw_device_data`. Key callbacks are the fixed-mask helpers, VF ISR allocation, `adf_vf2pf_notify_init`, `adf_vf2pf_notify_shutdown`, and the gen2 VF PF/VF/CSR/DC helper initializers.

## Control Flow
The primary control flow is `adf_init_hw_data_*iov()`, which fills the callback table before VF probe continues. Later common paths use those callbacks instead of PF-style admin, arbiter, or interrupt programming.

## Dependencies
It depends on common driver structures, gen2 config/CSR/DC support, and VF PF/VF messaging helpers.

## Integration Points
It is what lets the generic runtime treat a VF like a very small QAT device while keeping ownership-sensitive control paths on the PF side.

## Risks
The risk is overuse of no-op callbacks: if common code assumes PF semantics on a VF, failures will appear indirectly. The hard-coded VF topology also has to stay aligned with the PF/VF ABI.

## Test/Build Signals
Signals are successful VF bring-up, correct class-instance accounting, and working PF/VF init/shutdown notifications. There are no local tests.
