# Research: sources/gcc/libgomp/openacc_lib.h

## Purpose
Provides the Fortran-facing OpenACC runtime declaration layer for libgomp. It mirrors the C API from `openacc.h` as Fortran interfaces, constants, and generic procedures, covering scalar/array overloads, 32-bit and 64-bit lengths, ISO C binding interop, and async/finalize extensions.

## Important APIs/Data Structures
- Parameter constants defining:
- Device kinds and values (`acc_device_kind`, `acc_device_*`).
- Property kinds/values (`acc_device_property_kind`, `acc_property_*`).
- Async handle kind and values (`acc_handle_kind`, `acc_async_*`).
- `openacc_version = 201711`.
- Generic interfaces for core runtime operations such as `acc_get_num_devices`, `acc_set_device_type`, `acc_wait*`, `acc_init`, `acc_shutdown`, and `acc_on_device`.
- Generic scalar/array overload families for data routines like `acc_copyin`, `acc_create`, `acc_copyout`, `acc_delete`, `acc_update_*`, and their async/finalize forms.
- `bind(C)` interfaces for pointer-valued functions and raw memory-copy routines (`acc_malloc`, `acc_free`, `acc_map_data`, `acc_memcpy_*`, `acc_attach*`, `acc_detach*`).
- Uses unlimited polymorphic `type(*)`, assumed-rank `dimension(..)`, contiguous arrays, and `iso_c_binding` integer/pointer kinds.

## Control Flow
- This file is declarative, but its generic interfaces determine overload resolution for Fortran callers:
- Many routines expose three entry shapes: 32-bit length, 64-bit length, and assumed-rank array form.
- Compatibility aliases such as `acc_pcopyin` and `acc_pcreate` are expressed as generic procedures redirecting to the canonical interfaces.
- `bind(C)` declarations mark the subset that directly interoperates with C ABI functions returning or accepting `c_ptr`.

## Dependencies
- Relies on `iso_c_binding` within many interfaces.
- Comments require synchronization with `openacc.f90` and `config/accel/openacc.f90`.
- Depends conceptually on the C runtime APIs declared in `openacc.h`.

## Integration Points
- Used by Fortran OpenACC applications and the compiler-generated Fortran OpenACC runtime calls.
- Mirrors the implementation surface provided by `oacc-init.c`, `oacc-async.c`, `oacc-mem.c`, and friends.
- The comments note compilation expectations around `-std=f2008ts/gnu/legacy`, especially because assumed-rank `dimension(..)` is used.

## Risks
- This header must stay in sync with multiple other Fortran definition files and the C/OpenACC constants; divergence would produce ABI or semantic mismatches.
- Heavy overloading plus `NO_ARG_CHECK` pragmas reduce type safety and make misuse easier to compile.
- Standard support is constrained: comments state some language modes cannot compile this interface as written.

## Test/Build Signals
- Build compatibility depends on Fortran compiler support for assumed-rank and unlimited polymorphic arguments.
- Coverage should include both scalar-length and array generic resolution, plus `bind(C)` pointer interop.
- The explicit note about only working with `-std=f2008ts/gnu/legacy` is a strong build constraint signal.
