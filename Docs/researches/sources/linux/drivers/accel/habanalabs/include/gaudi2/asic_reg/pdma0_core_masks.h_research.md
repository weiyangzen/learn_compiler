# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_core_masks.h

## Purpose
This header defines bit masks and shifts for the `PDMA0_CORE` register block. It turns the DMA core's raw control and status registers into a usable field-level interface for enable/flush/halt, cache and outstanding limits, rate limiting, error causes, context/status reads, and power/debug instrumentation.

## Important APIs/Data Structures
Key bitfield groups include `CFG_0` enable, `CFG_1` halt/flush, `PROT`, `CKG`, read/write HBW/LBW outstanding and cache fields, rate-limit configuration, `ERR_CFG`, detailed `ERR_CAUSE` bits, status summaries (`STS0`, `STS1`), context/status read selectors and returned address fields, power-loop controls/status, and debug counters/status. The masks reveal that the DMA core exposes both policy registers and rich debug/inspection state.

## Control Flow
These masks define the host programming flow: enable the core, optionally halt or flush it, tune HBW/LBW read/write concurrency and cache hints, configure error handling, then monitor engine and context status through the `STS_*` fields. Error servicing depends on decoding `ERR_CAUSE` precisely; power and debug flows use the later `PWRLP_*` and `DBG_*` fields.

## Dependencies
The masks pair with `pdma0_core_regs.h`. They also complement `pdma0_core_ctx_regs.h`, whose committed contexts eventually surface through the core status fields decoded here.

## Integration Points
Any code configuring PDMA core performance or decoding PDMA faults integrates here. Without these masks, software would be forced to hard-code bit literals across one of the driver's more complex engine-control blocks.

## Risks
The main risk is silent misinterpretation. Several status registers pack counters, valid/ready flags, and addresses together; sloppy decoding can lead to false root-cause analysis. On the write side, wrong outstanding, cache, or rate-limit fields can change performance or ordering behavior in non-obvious ways.

## Test/Build Signals
Build-time signal is successful macro preprocessing. Runtime validation would include sensible status decoding during active DMA, accurate error-cause interpretation under injected failures, and predictable power/debug counters as the engine changes state.
