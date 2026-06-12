# Research: sources/linux/tools/testing/nvdimm/test/nfit_test.h

## Purpose
`nfit_test.h` declares the shared interface for NVDIMM/NFIT test modules and linker wrapper hooks. It defines test-only command payloads, Intel SMART/firmware structures, resource tracking structures, and prototypes for memory/resource/ACPI wrappers used by the nfit test environment.

## Important APIs/Data Structures
- `struct nfit_test_resource` tracks a fake resource, backing buffer, request list, device owner, lock, and request count.
- `struct nfit_test_request` records individual resource requests against a fake resource.
- NFIT test command payloads include `nd_cmd_translate_spa`, ARS error inject/clear/status structures, and status constants.
- Intel command definitions cover SMART, SMART threshold/injection, latch shutdown status, firmware update, and firmware activation data.
- `nfit_test_lookup_fn` and `nfit_test_evaluate_dsm_fn` are callback types installed by `nfit_test_setup()`.
- The `__wrap_*` prototypes declare replacement hooks for ioremap/memremap, resource insertion/removal/request/release, and ACPI evaluation.

## Control Flow
The header has no runtime control flow. Providers such as `nfit.c` and `ndtest.c` register lookup/evaluate callbacks through `nfit_test_setup()`. Wrapped kernel functions then use those callbacks to redirect mapping and ACPI DSM behavior to synthetic resources. `nfit_test_teardown()` resets that wrapper state.

## Dependencies
It depends on ACPI, list handling, UUIDs, resource types, and spinlock types. Several payloads also depend conceptually on libnvdimm and Intel NVDIMM command definitions included by consumers.

## Integration Points
This file is the contract between test modules and the wrapper layer. `get_nfit_res()` and the `__wrap_*` declarations let mocked memory/resource APIs resolve fake address ranges created by `nfit.c` or `ndtest.c`. The command payload structures are consumed by `nfit_test_ctl()` and by libnvdimm command tests that package `ND_CMD_CALL` requests.

## Risks
The packed payload structures must match ABI expectations exactly; field order or size changes can break command parsing. Some constants duplicate firmware or DSM command numbers and must remain aligned with the code that dispatches them. The wrapper prototypes imply link-time wrapping; missing wrapper flags in the build will lead to tests touching real kernel paths instead of fake resources.

## Test/Build Signals
Build success indicates consumers and wrappers agree on prototypes. Runtime signals include successful setup/teardown of mock callbacks, correct fake resource resolution by `get_nfit_res()`, and expected command behavior for translate-SPA, ARS injection, SMART, security, and firmware flows.
