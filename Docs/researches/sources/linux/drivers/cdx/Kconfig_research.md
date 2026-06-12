# Research: sources/linux/drivers/cdx/Kconfig

## Purpose
This Kconfig file defines the top-level `CDX_BUS` configuration symbol and pulls in the controller subdirectory Kconfig. It is the entry point for enabling the AMD/Xilinx CDX bus subsystem in the kernel build.

## Important APIs/data structures
- `config CDX_BUS`: boolean build gate for the CDX core.
- `source "drivers/cdx/controller/Kconfig"`: cascades controller-specific options after the bus core is enabled in menu configuration.

## Control flow
- During Kconfig parsing, this file introduces `CDX_BUS`.
- If selected, the associated objects in `drivers/cdx/Makefile` become eligible for compilation.
- The sourced controller Kconfig extends the build graph with the transport/controller driver options.

## Dependencies
- `depends on OF && ARM64 || COMPILE_TEST`: the real target is DT-based ARM64 systems, but compile coverage is allowed elsewhere.
- Downstream source files rely on this symbol to include the core bus and MSI support.

## Integration points
- Connects menu configuration to `drivers/cdx/Makefile`.
- Delegates controller-specific option definition to `drivers/cdx/controller/Kconfig`.
- Establishes the build-time contract for all files under `drivers/cdx`.

## Risks
- The dependency expression is concise and relies on Kconfig precedence; readers need to know it effectively targets `(OF && ARM64) || COMPILE_TEST`.
- Because the symbol is `bool`, the bus core cannot be built as a module independently of its controller choices.

## Test/build signals
- Successful enablement should cause `cdx.o`, `controller/`, and `cdx_msi.o` to appear in the build via the local Makefile.
- `COMPILE_TEST` is the main signal that maintainers expect build-only coverage on non-target architectures.
