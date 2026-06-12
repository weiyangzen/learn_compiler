# Research: sources/gcc/libgfortran/intrinsics/string_intrinsics.c

## Purpose
Hosts shared helper implementations used by frontend-lowered Fortran string intrinsics, and instantiates those helpers for both default characters and 4-byte characters.

## Important APIs and Data Structures
- `memset_char4(...)`: fills wide-character buffers.
- `memcmp_char4(...)`: comparison helper for `gfc_char4_t` sequences.
- Two macro-instantiated inclusions of `string_intrinsics_inc.c`, once for `char` and once for `gfc_char4_t`.

## Control Flow
The file defines low-level helpers for 4-byte character handling, then configures a macro environment (`CHARTYPE`, `SUFFIX`, `MEMSET`, `MEMCMP`) and includes `string_intrinsics_inc.c` twice. That inclusion emits the actual exported string helper routines for both character representations.

## Dependencies
- `libgfortran.h` for character typedefs and export helpers.
- `<string.h>` and `<assert.h>`.
- `string_intrinsics_inc.c` as a template body.

## Integration Points
The compiler frontend does not call standard intrinsic names here; instead it lowers intrinsic operations to the helper symbols emitted from the included template. This file is therefore the instantiation layer tying template logic to concrete runtime ABIs.

## Risks
- The include-template pattern makes symbol generation macro-sensitive; small macro mistakes would duplicate or misname large parts of the API.
- `memcmp_char4` imposes unsigned 32-bit ordering semantics, which must stay aligned with frontend and language expectations.

## Test/Build Signals
Signals include successful generation of both narrow and wide-character symbol families and correct behavior for mixed edge cases such as zero-length strings, padding, and character kind 4 comparisons. Build failures here often indicate template macro regressions rather than local logic errors.
