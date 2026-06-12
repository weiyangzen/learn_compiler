# Research: sources/gcc/libgfortran/io/write.c

## Purpose
`write.c` is the main formatted, list-directed, and namelist output implementation for `libgfortran`. It bridges parsed format descriptors and runtime unit state to concrete bytes written into external files, stream records, and internal character buffers.

## Important APIs/data structures
- `write_a`, `write_a_char4`, `write_l`, `write_i`, `write_iu`, `write_b`, `write_o`, `write_z`, `write_d`, `write_e`, `write_f`, `write_en`, `write_es`: exported formatting entry points by Fortran edit descriptor class.
- `list_formatted_write`, `namelist_write`: higher-level writers for list-directed and namelist output.
- `write_block`, `fbuf_flush_list`, `next_array_record`, `sseek`: lower-level buffer and record helpers consumed here.
- `st_parameter_dt`: carries current unit flags, formatting state, decimal/sign/rounding modes, child DTIO hooks, and namelist state.
- `fnode`: parsed format descriptor input.
- `namelist_info`: linearized description of namelist objects and derived-type components.
- `gfc_char4_t`: 4-byte character path used for internal units and UTF-8 conversion.

## Control flow
- Character output starts in `write_a` or `write_a_char4`, optionally rewrites stream newlines to CRLF, optionally applies `CC_FORTRAN` carriage-control translation, then copies padded content into the current output block.
- Integer/logical/BOZ paths normalize raw storage with `extract_int`/`extract_uint`, convert to printable strings, and route through `write_decimal`, `write_decimal_unsigned`, or `write_boz`.
- Floating-point paths allocate scratch/result buffers, delegate all numeric formatting decisions to `get_float_string` from `write_float.def`, then emit the finished string with `write_float_string`.
- List-directed output uses `list_formatted_write_scalar` to insert separators, dispatch by `bt` type, and optionally invoke user-defined formatted DTIO callbacks for `BT_CLASS`.
- Namelist output begins in `namelist_write`, prints `&NAME`, and recursively walks `namelist_info` through `nml_write_obj`, handling repeat counts, array subscripts, derived-type recursion, and DTIO fallbacks.

## Dependencies
- Includes `io.h`, `fbuf.h`, `format.h`, `unix.h`, and pulls in `write_float.def` directly.
- Depends on helpers declared in `libgfortran.h`, including descriptor macros, runtime error generation, string helpers, and allocation functions.
- Uses compile- and unit-level policy from `compile_options`, `options`, and `current_unit` flags.

## Integration points
- This file is the runtime sink behind formatted scalar transfers once transfer logic has selected a type/edit descriptor pair.
- It integrates with carriage-control handling, CRLF stream compatibility, internal-unit array record management, and user-defined derived-type I/O.
- `write_float.def` is not standalone; it is compiled as part of this file and relies on local helpers like `memcpy4` and `star_fill`.

## Risks
- Formatting correctness depends on many interacting flags: scale factor, rounding mode, decimal mode, sign policy, delimiter policy, internal-vs-external units, and character kind.
- The namelist recursion is structurally complex and easy to regress for derived-type arrays, repeat-count compression, or child DTIO error propagation.
- BOZ conversion has endian-sensitive fallback code for objects larger than the widest integer type.
- `CC_FORTRAN` modifies both buffer sizing and first-character semantics, so off-by-one mistakes would corrupt records.

## Test/build signals
- The file is large and self-contained, which usually indicates broad behavioral coverage through runtime I/O tests rather than unit tests.
- Conditional branches for `HAVE_CRLF`, `HAVE_GFC_INTEGER_16`, `HAVE_GFC_REAL_17`, and internal-unit character-kind handling imply target-matrix sensitivity during builds.
- Successful integration requires `write_float.def` to compile in the same translation unit and for all referenced runtime helpers/macros to match the active descriptor layout.
