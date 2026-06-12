# Research: sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.h

## Purpose
- Declares the public constructor for the dcn42 IRQ service implementation.
- Gives the display resource factory a small generation-specific interface without exposing the C file's register table or private mapping helpers.

## Important APIs/Data Structures
- `dal_irq_service_dcn42_create(struct irq_service_init_data *init_data)` returns a heap-allocated `struct irq_service` initialized for this generation.
- The header includes `../dce110/irq_service_dce110.h`, which in turn provides the shared IRQ service declarations used by this constructor, making `struct irq_service`, `struct irq_service_init_data`, and the common IRQ service contracts visible to callers.
- The include guard prevents duplicate declaration in large display-core builds.

## Control Flow
- There is no runtime logic in the header; callers include it, call the constructor, and then interact with the returned object through common IRQ service APIs.
- Allocation, table selection, and function-table assignment happen in the matching `.c` file.

## Dependencies
- Depends on the shared IRQ service type definitions and on the matching C object being linked into the AMD display build.
- Its declaration must stay synchronized with the constructor name and signature implemented by the generation-specific source file.

## Integration Points
- Included by resource creation code that chooses an IRQ service for the active DCN ASIC family.
- Connects ASIC-specific interrupt register metadata to the generic `irq_service` interface used by display interrupt handlers.

## Risks
- Constructor name drift between header and C file causes build or link failures.
- Including a different base header than peer DCN headers can hide expected common declarations; DCN 4.2 intentionally includes the DCE110 header path visible in this file.

## Test/Build Signals
- A successful build of the corresponding DCN IRQ service object and any resource factory that includes this header is the primary signal.
- Link errors mentioning `dal_irq_service_dcn42_create` indicate declaration/implementation or Makefile integration drift.
