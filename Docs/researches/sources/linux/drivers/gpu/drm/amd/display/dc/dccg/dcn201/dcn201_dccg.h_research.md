# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dccg/dcn201/dcn201_dccg.h

## Purpose

`dcn201_dccg.h` declares the DCN201 DCCG constructor used by resource initialization code to create a generation-specific DCCG object.

## Important APIs/Data Structures

- `dccg201_create()` accepts a DC context plus DCCG register, shift, and mask tables and returns a `struct dccg *`.
- The header relies on the common DCCG table structures defined by `dcn20_dccg.h` through users and implementation.

## Control Flow

The header is declarative. Its constructor declaration lets generation resource code instantiate a DCCG object whose function table handles DCN201-specific behavior.

## Dependencies

The header expects `struct dc_context`, `struct dccg_registers`, `struct dccg_shift`, `struct dccg_mask`, and `struct dccg` to be visible from surrounding includes or implementation context.

## Integration Points

This is the public generation hook for DCN201 resource construction. It connects ASIC-specific register tables to the common DCCG function interface.

## Risks

- The header does not include `dcn20_dccg.h`, so include ordering must provide the common type declarations.
- Prototype changes must stay synchronized with the implementation and resource construction call sites.
- Constructor failure is represented as a null pointer only.

## Test/Build Signals

Build validation comes from DCN201 resource code including this header and linking with `dcn201_dccg.c`. Runtime validation is successful DCCG construction during DCN201 device initialization.
