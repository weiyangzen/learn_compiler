# Research: sources/linux/arch/alpha/kernel/machvec_impl.h

## Purpose
This header provides macro templates used to instantiate Alpha machine vectors. It abstracts recurring MMU, I/O, HAE, and aliasing boilerplate so per-platform machine-vector definitions can be concise and consistent.

## Important APIs/Data Structures
- HAE-address macros such as `IRONGATE_HAE_ADDRESS`, `TSUNAMI_HAE_ADDRESS`, and related overrides.
- `DO_EV5_MMU`, `DO_EV6_MMU`, `DO_EV7_MMU`: fill the machine-vector MMU-related `max_asn` field.
- `IO_LITE()` and `IO()`: populate the machine vector’s accessor methods, `iack_sc`, PCI ops, and TBI callback from a naming convention.
- Platform composition macros like `DO_TSUNAMI_IO`, `DO_WILDFIRE_IO`, `DO_PYXIS_IO`.
- `__initmv` and `ALIAS_MV(system)`: handle generic-vs-non-generic machine-vector storage and aliasing.

## Control Flow
The header is macro-only. At compile time, platform definition files expand these helpers to build `struct alpha_machine_vector` initializers. In generic kernels, vectors are placed in `.init.data` and later copied into `alpha_mv`; in non-generic kernels, one vector is kept live and aliased directly to `alpha_mv`.

## Dependencies
- Assumes platform headers define conventional symbol sets like `tsunami_readb`, `tsunami_pci_ops`, `TSUNAMI_IACK_SC`, and similar.
- Depends on `alpha_mv` layout and fields such as `hae_cache`, `mv_ioread8`, `pci_ops`, and `mv_pci_tbi`.

## Integration Points
- Central compile-time glue for nearly every Alpha platform machine-vector definition.
- Connects chipset files like `core_tsunami.c`, `core_wildfire.c`, and `io.c` to the machine-vector dispatch surface used throughout the architecture.

## Risks
- Heavy macro indirection can hide missing symbol mismatches until compile or link time.
- The naming convention baked into `CAT()`/`IO()` means platform helper names must follow the exact expected pattern.
- Generic/non-generic aliasing rules are subtle; mistakes can leave `alpha_mv` undefined or duplicated.

## Test/Build Signals
- Build signals: successful platform machine-vector compilation/linking is the main validation of this header.
- Runtime signals are indirect: a miswired vector breaks basic I/O, PCI, or interrupt behavior very early in boot.
- No tests exist in the header.
