# Research: sources/linux/tools/testing/nvdimm/test/iomap.c

## Purpose
This file implements the nfit test I/O mapping and resource interposition layer. It supplies `--wrap` targets used by the nvdimm test build so real driver code can operate on synthetic nfit resources backed by test buffers.

## Important APIs/data structures
- `iomap_head` and `iomap_ops` hold registered lookup and DSM-evaluation callbacks under RCU.
- `nfit_test_setup()` registers callbacks; `nfit_test_teardown()` unregisters them.
- `get_nfit_res()` and `__get_nfit_res()` map a resource address to `struct nfit_test_resource`.
- `__wrap_devm_ioremap()`, `__wrap_devm_memremap()`, `__wrap_devm_memremap_pages()`, `__wrap_memremap()`, `__wrap_ioremap()`, and `__wrap_ioremap_wc()` redirect mappings into test buffers when the address belongs to an nfit resource.
- `__wrap_iounmap()`, `__wrap_memunmap()`, and `__wrap_devm_memunmap()` suppress unmap calls for test buffers.
- Resource wrappers implement request/release/insert/remove behavior for fake resources.
- ACPI wrappers intercept `_FIT` object evaluation and DSM evaluation.

## Control flow
Tests call `nfit_test_setup()` with lookup callbacks, adding `iomap_ops` to an RCU list. Each wrapped mapping or resource function first checks whether the address belongs to a synthetic nfit resource. If so, it returns or manages test-buffer state; otherwise it falls back to the real kernel function. Resource requests are tracked in each `nfit_test_resource` under its spinlock, with devres integration for device-managed releases. Teardown removes callbacks and waits for RCU readers.

## Dependencies
The file depends on Linux memremap, RCU list, ioport, module, ACPI, I/O, MM, devres, percpu-ref, completion, and the local `nfit_test.h` definitions for resource and callback types.

## Integration points
The parent nvdimm `Kbuild` lists linker `--wrap` flags that target this file's `__wrap_*` functions. `pmem-dax.c` and `dax-dev.c` use `get_nfit_res()` to detect vmalloc-backed test resources. ACPI NFIT tests use the `_FIT` and DSM wrappers to provide synthetic firmware responses.

## Risks
Correctness depends on exact parity between wrapped symbol names in Kbuild and functions implemented here. Address lookup uses synthetic resource ranges and pointer casts, so wrong resource registration can misclassify real addresses. Resource tracking must avoid duplicate busy ranges and must release devres-backed requests correctly. The `devm_memremap_pages()` path manually initializes and kills a `percpu_ref`, so lifecycle mistakes can hang or leak.

## Test/build signals
Build/link success confirms all wrapped symbols are present. Runtime signals include successful synthetic buffer mappings, tracked resource requests in `nfit_res->requests`, ACPI `_FIT` buffers returned from test resources, DSM callback results, and warnings for mismatched or duplicate resource releases.
