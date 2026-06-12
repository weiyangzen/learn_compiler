# Research: sources/linux/include/linux/cdx/bitfield.h

## Purpose
Provides CDX-specific little-endian 32-bit field extraction and population macros for firmware or hardware protocol dwords.

## Important APIs/Data Structures
`struct cdx_dword` wraps a little-endian 32-bit value. Macros compute field low/high bits and widths, extract fields with `CDX_DWORD_FIELD()`, insert fields with `CDX_INSERT_FIELD(S)`, populate dwords with `CDX_POPULATE_DWORD_*`, and set all bits with `CDX_SET_DWORD()`.

## Control Flow
There is no runtime control flow beyond macro expression evaluation. Population macros build masks through `FIELD_PREP()` and store little-endian dword values.

## Dependencies
Includes `linux/bitfield.h` and uses endian conversion helpers available in kernel context.

## Integration Points
Used by CDX MCDI protocol helpers and CDX controller/device code that exchanges packed dword protocol messages.

## Risks
Field macros require companion `*_LBN` and `*_WIDTH` definitions. Passing out-of-range values can be caught by bitfield helpers or truncate depending on expression context.

## Test/Build Signals
Compile catches missing field definitions. Tests should compare encoded dwords and extracted fields against protocol examples.
