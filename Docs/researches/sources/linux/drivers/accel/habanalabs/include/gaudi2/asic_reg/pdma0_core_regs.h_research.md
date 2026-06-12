# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_core_regs.h

## Purpose
This header defines the engine-wide register map for the `PDMA0` DMA core. It covers global enable and flush control, HBW/LBW read and write tuning, completion-write policy, error configuration, status, and debug/power-management registers.

## Important APIs/Data Structures
Major groups include `CFG_0`, `CFG_1`, `PROT`, and `CKG`; separate HBW/LBW read and write controls for max outstanding requests, cache values, and rate-limiting; `WR_COMP_*` controls for completion writes; `ERR_CFG`, `ERR_CAUSE`, and error message address/data registers; `STS*` fields and context readback selector/result registers; plus power-loop and debug registers. The structure is engine-centric, while actual transfer descriptors live in the context header.

## Control Flow
Driver flow usually starts here by enabling the engine, setting global protection/clock/policy, and tuning read/write concurrency. Context programming then happens through `pdma0_core_ctx_regs.h`, after which the core executes work and exposes status, debug, and error information through this register map. Halt or flush operations also originate here.

## Dependencies
This header depends on `pdma0_core_masks.h` for field definitions and interacts closely with `pdma0_core_ctx_regs.h` and `pdma0_core_ctx_axuser_regs.h`. It is the top-level control surface for the PDMA core within the Gaudi2 register family.

## Integration Points
Engine bring-up, throttling, reset recovery, fault handling, and status/debug tooling integrate here. Any code that commits PDMA contexts will also need this block to confirm the engine is enabled and healthy.

## Risks
Global PDMA policy lives here, so misconfiguration can affect every transfer. Improper flush or halt use can strand in-flight work, and overly aggressive outstanding limits or cache hints can stress downstream memory paths. Error-message address programming is another sharp edge because it redirects how hardware reports faults.

## Test/Build Signals
Compile-time signal is macro availability. Runtime signals would include successful engine enablement, expected status counter movement during DMA traffic, meaningful debug reads, and accurate error reporting when malformed contexts or memory faults are introduced.
