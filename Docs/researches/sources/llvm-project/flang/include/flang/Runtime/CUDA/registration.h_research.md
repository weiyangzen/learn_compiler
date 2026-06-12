# Research: sources/llvm-project/flang/include/flang/Runtime/CUDA/registration.h

## Purpose

This header declares CUDA module, function, and variable registration entry points used by CUDA Fortran runtime and generated code.

## Important APIs/data structures

- `CUFRegisterModule` registers a CUDA module image and returns a module handle.
- `CUFRegisterFunction` registers a device function symbol and name with a module.
- `CUFRegisterVariable` registers a device variable symbol and size.
- `CUFRegisterExternalVariable` registers a host-resident module variable under unified-memory mode so the device symbol maps to host storage.
- `CUFRegisterManagedVariable` registers a managed variable and lets runtime populate unified memory addresses.
- `CUFInitModule` finalizes a module after variables have been registered.

## Control flow

Generated module initialization code registers the module image, registers functions and variables against that module handle, then calls `CUFInitModule` after variable registration. Managed and external variable registration paths establish address mappings used by later descriptor or kernel operations.

## Dependencies

The header includes entry-name macros, `<cstddef>`, and `<cstdint>`. It uses raw pointers and C ABI declarations for compatibility with generated code and CUDA registration mechanisms.

## Integration points

- Kernel launch wrappers rely on functions having been registered.
- Global descriptor synchronization and device address lookup depend on variable registration.
- Unified and managed memory modes use the external and managed variable APIs.
- Runtime initialization order must coordinate with `CUFInit`.

## Risks

- Module handles are passed as `void **`, so type safety is minimal.
- Registration order matters; module initialization before all variables are registered can miss mappings.
- External host-resident variables require system support for unified memory behavior.
- Symbol names, host symbols, and sizes must match generated code exactly.

## Test/build signals

Tests should verify module registration order, function lookup for launches, device variable registration, managed variable pointer population, external variable mapping under unified mode, and behavior when multiple modules are initialized.
