# Research: sources/linux/lib/vdso/datastore.c

## Purpose
This file allocates, initializes, and maps generic vDSO data pages, including time data, getrandom data, optional architecture data, and time-namespace vvar behavior.

## Important APIs/Data Structures
It defines boot-time `vdso_initdata`, exported kernel pointers `vdso_k_time_data`, `vdso_k_rng_data`, and optionally `vdso_k_arch_data`. Key functions/data are `vdso_setup_data_pages()`, `vvar_fault()`, `vdso_vvar_mapping`, and `vdso_install_vvar_mapping()`.

## Control Flow
Early data pointers initially refer into the static aligned `vdso_initdata` area. `vdso_setup_data_pages()` allocates real pages, splits them for individual user mappings, copies initialized data, and redirects feature-specific pointers to their page offsets. `vvar_fault()` maps the requested vvar page based on `vmf->pgoff`, handles time namespace remapping by inserting both real and namespace pages where needed, rejects unsupported offsets with `VM_FAULT_SIGBUS`, and returns a refcounted page. `vdso_install_vvar_mapping()` installs the special `[vvar]` mapping with read, IO, sealed, and no-dump flags.

## Dependencies
The file depends on page allocation, special mappings, time namespace helpers, vDSO datapage layout constants, and config symbols for generic gettimeofday, getrandom, and arch data.

## Integration Points
Architecture vDSO setup code calls `vdso_setup_data_pages()` and installs the mapping through `vdso_install_vvar_mapping()`. Generic vDSO gettimeofday/getrandom code reads data from the pages backed here.

## Risks
Page offsets must match `vdso/datapage.h` layout. Time namespace mappings intentionally reorder pages, so folio optimizations are avoided. Unsupported feature offsets must signal bus errors rather than exposing wrong pages.

## Test/Build Signals
Boot success without the allocation panic is the first signal. Runtime signals include successful `[vvar]` faults for enabled pages, SIGBUS for disabled/invalid pages, and correct time namespace page substitution.
