# Research: sources/linux/drivers/media/platform/qcom/iris/iris_hfi_gen2.h

## Purpose
`iris_hfi_gen2.h` declares the public entry points and per-instance extension for second-generation Iris HFI. Gen2 uses the generic `iris_inst` plus private packet and subscription state needed by header/packet HFI messages.

## Important APIs/data structures
`struct iris_inst_hfi_gen2` embeds `struct iris_inst`, a reusable `struct iris_hfi_header *packet`, booleans tracking input/output port-settings-change subscription programming, per-frame info, and source/destination subscription parameter snapshots. `to_iris_inst_hfi_gen2()` recovers the wrapper from the base instance. Public functions initialize command/response ops and allocate an instance.

## Control flow
When gen2 is selected, callers allocate `iris_inst_hfi_gen2`, use the embedded `inst` everywhere generic code expects `struct iris_inst`, and gen2 command/response code uses the wrapper for packet construction and source-change bookkeeping.

## Dependencies
It includes `iris_instance.h` and relies on gen2 packet definitions for `struct iris_hfi_header` and frame/subscription types via included dependency chains.

## Integration points
Gen2 command and response implementations use `to_iris_inst_hfi_gen2()`. Common code remains generation-neutral by storing only `struct iris_inst *`.

## Risks
The container cast is only valid for instances allocated by `iris_hfi_gen2_get_instance()`. Mixing gen1 allocation with gen2 ops would corrupt memory. The reusable packet buffer must be allocated/freed in session open/close.

## Test/build signals
Build with gen2 enabled and run session open/close, source-change handling, property subscription, and buffer queueing to validate wrapper allocation and packet lifetime.
