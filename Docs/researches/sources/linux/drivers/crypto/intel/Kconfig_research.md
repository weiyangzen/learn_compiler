# Research: sources/linux/drivers/crypto/intel/Kconfig

## Purpose
This Kconfig file is the Intel crypto-driver menu aggregator under `drivers/crypto`. It does not define options itself; it pulls Intel subdriver configuration menus into the kernel configuration tree.

## Important APIs/data structures
- `source "drivers/crypto/intel/keembay/Kconfig"`
- `source "drivers/crypto/intel/ixp4xx/Kconfig"`
- `source "drivers/crypto/intel/qat/Kconfig"`
- `source "drivers/crypto/intel/iaa/Kconfig"`

These `source` directives are the only substantive mechanism in the file.

## Control flow
- During Kconfig processing, the build system loads this file and recursively includes the four Intel crypto subtrees.
- Option visibility and dependency resolution for Intel crypto accelerators therefore flow through the subdriver Kconfig files rather than this wrapper.

## Dependencies
- Kconfig parser support for `source`.
- The existence of the referenced subdriver Kconfig files in the expected paths.

## Integration points
- Integrates Intel IAA, QAT, Keem Bay, and IXP4xx crypto configuration into the top-level kernel crypto-driver configuration hierarchy.
- The presence of the IAA include is the configuration entry point for the Intel compression accelerator driver covered by the other listed files.

## Risks
- The file is simple, but path drift or removal of a sourced Kconfig file would break menu composition.
- Because it is only a dispatcher, misconfiguration bugs are more likely to hide in subdriver Kconfig files than here.

## Test/build signals
- Build/configuration signal is binary: the relevant Intel submenus appear only if these `source` directives resolve successfully.
- There are no direct tests or symbols defined in this file.
