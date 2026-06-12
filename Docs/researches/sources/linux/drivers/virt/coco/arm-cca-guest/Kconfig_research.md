# Research: sources/linux/drivers/virt/coco/arm-cca-guest/Kconfig

## Purpose
Defines the Arm CCA guest attestation driver option.

## Important APIs/Data Structures
`config ARM_CCA_GUEST` is a tristate prompt for the Arm CCA guest driver. It depends on `ARM64` and selects `TSM_REPORTS`.

## Control Flow
When enabled, Kbuild can build `arm-cca-guest.o`, and shared TSM report infrastructure is selected so the driver can register attestation report operations.

## Dependencies
Requires Arm64 and the TSM configfs report interface. The runtime driver further depends on Realm execution state.

## Integration Points
This option is sourced from top-level CoCo Kconfig and paired with the subdirectory Makefile. The module name is documented as `arm-cca-guest`.

## Risks
The prompt text says "request and attestation report", but behavior is clear from the implementation. Enabling on Arm64 non-Realm systems still builds the driver, but module init returns `-ENODEV` outside Realm world.

## Test/Build Signals
Config/build tests should ensure `ARM_CCA_GUEST=m/y` selects `TSM_REPORTS` and emits `arm-cca-guest.o`.
