# Research: sources/linux/drivers/media/platform/qcom/iris/iris_hfi_gen1.h

## Purpose
`iris_hfi_gen1.h` declares the public entry points for the first-generation Iris HFI implementation. It lets platform/probe code install gen1 command and response operation tables and allocate a gen1-compatible instance object.

## Important APIs/data structures
The header declares `iris_hfi_gen1_command_ops_init()`, `iris_hfi_gen1_response_ops_init()`, and `iris_hfi_gen1_get_instance()`. It forward-declares `struct iris_core` and `struct iris_inst`.

## Control flow
The header supports generation selection: command ops init assigns `core->hfi_ops`, response ops init assigns `core->hfi_response_ops`, and instance allocation returns a plain `struct iris_inst` for gen1 sessions.

## Dependencies
Implementation lives in `iris_hfi_gen1_command.c` and `iris_hfi_gen1_response.c`; protocol definitions live in `iris_hfi_gen1_defines.h`.

## Integration points
Platform setup code uses this header when the selected hardware/firmware speaks gen1 HFI. Common code then calls through the generic HFI op tables.

## Risks
Gen1 does not wrap instances in a larger private structure, unlike gen2. Callers must not assume gen2-only private fields exist when this allocator is used.

## Test/build signals
Build with a gen1 platform enabled and verify command/response ops are installed, session open returns an instance, and basic decode/encode command flow works through generic HFI hooks.
