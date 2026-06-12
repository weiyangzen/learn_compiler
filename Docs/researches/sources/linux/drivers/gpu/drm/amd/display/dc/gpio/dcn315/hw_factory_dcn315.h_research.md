# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn315/hw_factory_dcn315.h

## Purpose
Declares the DCN 3.1.5 GPIO hardware factory initializer.

## Important APIs/Data Structures
Exports `dal_hw_factory_dcn315_init(struct hw_factory *factory)`.

## Control Flow
No executable behavior is present.

## Dependencies
No includes; `struct hw_factory` must be declared by the including file.

## Integration Points
Used by top-level factory dispatch for DCN 3.15.

## Risks
Only DCN 3.15 paths exercise this declaration, so regressions can be hardware/version specific.

## Test/Build Signals
DCN 3.15 build coverage validates the contract.
