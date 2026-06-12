# Research: sources/gcc/libgcobol/libgcobol.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_c8aacdd29d76_0001: lines 1-8747
- chunk_c48bfbb68cc0_0002: lines 8748-13005

## Synthesized Findings

### chunk_c8aacdd29d76_0001 lines 1-8747

# Chunk Research: chunk_c8aacdd29d76_0001

Source path: `sources/gcc/libgcobol/libgcobol.cc`
Line range: 1-8747

## Scope

This chunk covers the beginning and large middle of `libgcobol.cc`, a GCC COBOL runtime implementation. It includes runtime global state, exception/declarative status scaffolding, program state management, numeric conversion and rounding, date/time intrinsics, comparison and collation helpers, table/file sort and merge support, variable initialization, MOVE and DISPLAY/ACCEPT support, STRING support, floating-point conversion, bit operations, UPSI initialization, classification predicates, encoding conversion helpers, and the first part of environment-variable ACCEPT handling.

The chunk ends inside `accept_envar` at line 8747, immediately after `exception_raise(ec_argument_imp_environment_e);`; the closing return/brace and public wrappers begin outside this chunk.

## APIs and Entry Points

Exported C runtime APIs visible in this chunk include:

- `__gg__set_truncation_mode`, `__gg__current_collation`, `__gg__abort`, `__gg__mabort`.
- Locale/program state helpers: `__gg__get_decimal_point`, `__gg__get_decimal_separator`, `__gg__get_default_currency_string`, `__gg__set_program_name`, `__gg__push_program_state`, `__gg__pop_program_state`, `__gg__decimal_point_is_comma`, `__gg__initialization_values`, `__gg__init_program_state`.
- Numeric helpers: `__gg__power_of_ten`, `__gg__scale_by_power_of_ten_1`, `__gg__scale_by_power_of_ten_2`, `__gg__dirty_to_binary_source`, `__gg__dirty_to_binary`, `__gg__dirty_to_float`, `__gg__get_integer_binary_value`, `__gg__double_to_target`, `__gg__binary_value_from_field`, `__gg__binary_value_from_qualified_field`, `__gg__float128_from_field`, `__gg__float128_from_qualified_field`, `__gg__integer_from_qualified_field`, `__gg__int128_to_field`, `__gg__int128_to_qualified_field`, `__gg__float128_to_field`, `__gg__float128_to_qualified_field`.
- Date/time helpers: `__gg__field_from_string`, `__gg__get_date_yymmdd`, `__gg__get_date_yyyymmdd`, `__gg__get_date_yyddd`, `__gg__get_yyyyddd`, `__gg__get_date_dow`, `__gg__clock_gettime`, `__gg__get_date_hhmmssff`.
- Comparison and class condition helpers: `__gg__setop_compare`, `__gg__compare_field_class`, `__gg__compare_2`, `__gg__compare`.
- Sorting/merging: `__gg__sort_table`, `__gg__file_sort_ff_input`, `__gg__file_sort_ff_output`, `__gg__sort_workfile`, `__gg__merge_files`.
- Initialization and movement: `__gg__initialize_variable`, `__gg__initialize_variable_clean`, `__gg__memdup`, `__gg__psz_to_alpha_move`, `__gg__move`, `__gg__move_literala`.
- Display/input/string: `__gg__string`, `__gg__display`, `__gg__display_clean`, `__gg__display_string`, `__gg__accept`.
- Bit/class/encoding helpers: `__gg__bitop`, `__gg__bitwise_op`, `__gg__onetime_initialization`, `__gg__classify`, `__gg__convert_encoding`, `__gg__convert_encoding_length`.

Important internal helpers include `ec_status_t`, `program_state`, `edited_to_binary`, endian conversion helpers, `get_binary_value_local`, `value_is_too_big`, `int128_to_int128_rounded`, `f128_to_i128_rounded`, `int128_to_field`, `format_for_display_internal`, `compare_88`, `get_float128`, `interconvert`, `compare_strings`, `compare_two_records`, `sort_contents`, `init_var_both`, `alpha_to_alpha_move_from_location`, `alpha_to_alpha_move`, `move_string`, `brute_force_trim`, `normalize_for_inspect_format_4`, `display_both`, `mangler_core`, `not_mangled_core`, `float128_to_int128`, `float128_to_location`, classification helpers, and partial `accept_envar`.

## Control Flow

Program initialization flows through `__gg__onetime_initialization` for UPSI setup and `__gg__init_program_state`/`initialize_program_state` for encoding, collation, currency, decimal, quote, low/high value, and initial-character defaults. Nested program calls use `__gg__push_program_state` and `__gg__pop_program_state` to snapshot/restore global runtime settings.

Exception/declarative state is represented early but not fully completed in this chunk. `ec_status_t::update` snapshots the global exception code, source location, statement text, stashed file status from `__gg__file_stashed`, enabled exception set, and declaratives. Later chunks are expected to perform matching and default handling using this state.

Numeric conversion generally flows through `get_binary_value_local` for source-to-`__int128` extraction and `int128_to_field` for `__int128`-to-target writes. `get_binary_value_local` dispatches by `cblc_field_t::type` across display, edited, binary, Bin5/index/pointer, packed, literal, and alphanumeric/group dirty-string cases. `int128_to_field` applies scaled PICTURE handling, decimal alignment, rounding, size-error detection, sign handling, and then writes bytes according to target representation.

Floating conversion has two directions. `get_float128`/`__gg__float128_from_*` normalize float and numeric fields to `GCOB_FP128`; `float128_to_location` writes `GCOB_FP128` back into float or fixed-point targets, using `float128_to_int128` and rounding/error bits for fixed-point targets.

Comparison starts in `__gg__compare`, which prepares offsets/sizes and delegates to `__gg__compare_2`. That dispatcher handles class-condition RHS, figurative constants, alpha-alpha comparisons, numeric-numeric comparisons, float/numeric mixed comparisons, and alpha/numeric pseudo-move comparisons. If no direct rule matches, it recursively swaps operands once and reverses the result. String comparison uses `interconvert` to normalize encodings, `compare_strings` to handle ALL/repeated strings and space extension, and `uber_compare`/`collation_position` for collation-aware character comparison.

Sorting uses a global `sorter` descriptor. `__gg__sort_table` copies table rows into a normalized memory buffer with record-size prefixes, sorts record offsets with `std::sort`, then writes records back. `__gg__sort_workfile` reads a work file into the same offset-buffer shape, sorts it, reopens the work file for writing, and writes sorted records back. `__gg__merge_files` repeatedly selects the smallest current record among already sorted input files and writes it to the work file, raising `ec_sort_merge_sequence_e` if an input sequence regresses.

Variable initialization enters `init_var_both` through `__gg__initialize_variable` or `__gg__initialize_variable_clean`. It resolves child data pointers from parents, skips BASED/external/redefined/level 66/level 88 and parent-initialized cases, temporarily masks `blank_zero_e`, then initializes each table occurrence by type using explicit initial bytes, default bytes, spaces, zeroes, signs, or null pointer values.

MOVE processing enters `__gg__move` or literal-specific `__gg__move_literala`. The dispatcher coerces refmods to alphanumeric, handles some figurative constants to numeric storage with direct fill, then branches by destination type. Alpha moves use encoding conversion and justification/fill in `alpha_to_alpha_move*`; numeric moves use binary extraction and `__gg__int128_to_qualified_field`; float sources and targets use float conversion helpers; edited destinations format through display strings and picture conversion helpers.

Display enters `display_both`, formats fields with `format_for_display_internal`, converts to console encoding with `__gg__iconverter`, writes to a supplied descriptor, and optionally writes newline. ACCEPT reads from stdin one byte at a time, with special CONSOLE behavior for newline termination and SYSIN/SYSIPT punched-card-like behavior, then moves or parses the buffer into the target field.

`__gg__string` implements COBOL STRING. It takes compact integer counts and `cblc_referlet_t` references, normalizes source and delimiter fields to UTF-32 with `normalize_for_inspect_format_4`, copies source text up to delimiters into the destination encoding, detects overflow, and updates an optional POINTER field.

The chunk ends during environment-variable accept support. `accept_envar` converts and trims an environment variable name, calls `getenv`, writes a found value to the target with `__gg__field_from_string`, and raises `ec_argument_imp_environment_e` on miss.

## State

Global exception and runtime location variables are declared near the top: `__gg__exception_code`, file status/name, program/section/paragraph/source/line/statement, default compute error, `__gg__rdigits`, `__gg__main_called`, `__gg__entry_index`, and `__gg__unique_prog_id`.

Static exception snapshots include `last_exception_*`, `last_exception_file_*`, `sv_from_raise_statement`, `ec_status`, `ec_stack`, `enabled_ECs`, and `declaratives`. This chunk initializes and updates some of that state but later chunks appear responsible for full exception matching, clearing, and default handling.

Call/entry state includes `accessible_programs`, `accessible_pointers`, `__gg__call_parameter_signature`, `__gg__call_parameter_count`, `__gg__call_parameter_lengths`, `__gg__entry_location`, and `__gg__exit_address`. These globals are mostly declared here and used more fully outside this line range.

Program configuration state is stored in `program_states`, a stack of `program_state` values. Macros `collated`, `program_name`, and `currency_signs` read/write the current stack top. Global runtime variables such as `__gg__decimal_point`, `__gg__decimal_separator`, `__gg__quote_character`, `__gg__display_encoding`, `__gg__national_encoding`, `__gg__currency_signs`, `__gg__working_init`, and `__gg__local_init` are synchronized from this stack.

Sort state is held in static `encoding_for_sort` and static `for_sort_table sorter`; all sort/merge comparison helpers rely on this shared global descriptor.

Other static mutable state includes `truncation_mode`, `sv_suppress_eof_ec`, static reusable display/move buffers inside helper functions, and static formatting buffers returned by name mangling helpers.

## Dependencies

This code depends heavily on project headers and runtime contracts:

- `common-defs.h`, `libgcobol.h`, `io.h`, `gcobolio.h`, `gfileio.h`, `ec.h`, `exceptl.h`, `charmaps.h`, `valconv.h`, `libgcobol-fp.h`, and `stringbin.h`.
- COBOL runtime structs/enums such as `cblc_field_t`, `cblc_file_t`, `cblc_referlet_t`, `cbl_encoding_t`, `cbl_field_type_t`, `cbl_round_t`, `classify_t`, `bitop_t`, `ec_type_t`, `file_status_t`, file organization/status enums, and field attribute bits.
- Encoding helpers `__gg__get_charmap`, `__gg__iconverter`, `__gg__miconverter`, `__gg__realloc_if_necessary`, and charmap methods such as `getch`, `putch`, `memset`, `mapped_character`, `stride`, `figconst_character`, `decimal_point`, and sign-digit helpers.
- Numeric packing/editing helpers from other files: `__gg__numeric_display_to_binary`, `__gg__packed_to_binary`, `__gg__binary_to_string_encoded`, `__gg__binary_to_string_ascii`, `__gg__binary_to_packed`, `__gg__string_to_numeric_edited`, `__gg__string_to_alpha_edited`, `__gg__remove_trailing_zeroes`.
- File I/O helpers `__gg__file_read`, `__gg__file_write`, and `__gg__file_reopen`.
- Exception helpers `exception_raise`, `__gg__file_stashed`, and later exception APIs outside this range.
- Platform APIs and C/C++ libraries: `malloc/realloc/free`, `memcpy/memmove/memset`, `abort`, `getenv`, `read`, `write`, `clock_gettime`/`gettimeofday`, `localtime/localtime_r`, `mktime`, `strtod`, `strtofp128`, `strfromfp128`, wide classification functions, `std::vector`, `std::stack`, `std::unordered_map`, `std::sort`, and `std::u32string`.

## Risks and Edge Cases

The file uses many static/global mutable buffers and state holders. `program_states`, `sorter`, `encoding_for_sort`, `ec_status`, static formatting buffers, and static display/move buffers make these routines non-reentrant and likely not thread-safe.

Several helpers abort on unsupported or unexpected inputs rather than returning recoverable errors: unknown field types in conversion, display, move, classification, numeric-edited class tests, unsupported class types, and invalid power-of-ten exponents.

The requested line range ends inside `accept_envar`; a chunk-only reader cannot confirm its cleanup/return path or the exported wrappers without the next chunk.

`DEBUG_MALLOC` defines a replacement `malloc` that calls `malloc` recursively in this file if enabled as written, which would be dangerous unless macro/interposition behavior elsewhere changes resolution.

Some validation logic looks suspicious in this chunk. In `is_numeric_display_numeric`, the separate-sign checks use `if (digits < digits_e || sign not +/-)`, which appears to fail whenever there is room for a sign rather than when there is not; this may be intentional only if surrounding pointer movement semantics differ, but it is worth cross-checking with tests.

`__gg__dirty_to_float` decrements `length` by characters but uses `charmap->getch` with potentially multi-byte encodings; unlike `__gg__dirty_to_binary`, it does not consistently subtract `stride`, so non-single-byte numeric text could be mishandled.

`move_string` computes `count = min(dest_length, source_length)` before conversion and then copies from `converted`, but `source_length` may differ from converted byte length when encodings have different strides.

`format_for_display_internal`, `__gg__compare_2`, `display_both`, and MOVE logic often use static malloc buffers and `strlen` on data that may be in multi-byte encodings or may include NUL-like bytes. Some branches account for charmap stride, but coverage is uneven.

Sort/merge uses the global `sorter` descriptor and shared `encoding_for_sort`; nested or concurrent sorts would corrupt comparison context.

Several memory allocations use `malloc`/`realloc` without immediate null checks, though many use `massert`. Some `realloc` calls assign directly to the live pointer, losing the old pointer on failure.

Numeric overflow/size handling is partly encoded as `compute_error` bits and partly as truncation behavior. The exact runtime exception path for these bits is outside this chunk.

Floating NaN/Inf detection in `float128_to_int128` compares with `INFINITY` and `NAN`; direct `value == NAN` is normally false for NaN, so underflow/invalid handling may depend on later code or may be incomplete.

## Unresolved Cross-Chunk References

`__gg__move` is forward-declared at line 83 and fully implemented in this chunk, but many helper functions it calls are defined elsewhere: string/packed/numeric editing, charmap conversion, allocation growth, and exception helpers.

Exception handling is only partially visible. This chunk defines state and `ec_status_t`, but functions such as `__gg__check_fatal_exception`, `__gg__exception_push`, `__gg__exception_pop`, `__gg__clear_exception`, `__gg__match_exception`, `__gg__set_exception_code`, and exception intrinsic functions are outside this range.

Dynamic call and ENTRY-related globals are declared here, but routine lookup, cancellation, command-line argument handling, and call stack APIs begin later in the file.

`accept_envar` is incomplete at the line boundary. Lines after 8747 are needed to confirm return behavior and to document exported environment-variable ACCEPT wrappers such as `__gg__accept_envar`.

The file sort functions depend on file I/O semantics and status fields from `gfileio`/`gcobolio`; the actual read/write/open behavior and how `sv_suppress_eof_ec` interacts with exception setting are outside this chunk.

The exact definitions of field attribute bits, encoding constants, figurative constant data globals, default high/low value behavior, and `MAX_FIXED_POINT_DIGITS` come from included headers or other source files.


### chunk_c48bfbb68cc0_0002 lines 8748-13005

# Chunk Research: chunk_c48bfbb68cc0_0002

Source: `sources/gcc/libgcobol/libgcobol.cc`
Line range: 8748-13005

## Scope

This chunk covers a broad middle slice of the GNU COBOL runtime support library in `libgcobol.cc`. It starts at the closing lines of a preceding routine, then defines runtime entry points for environment variables, command-line arguments, pointer assignment, alphabet/collation setup, call dispatch, BY VALUE parameter movement, `UNSTRING`, cancellation tracking, exception/declarative handling, pseudo-return stacks, floating conversions, exception inquiry functions, dynamic CALL lookup, variable initialization/mirroring, sleep/allocation/deallocation, module-name inquiry, environment/argument special registers, file descriptor fallback, reference string construction, string search, `CONVERT`, debug helpers, and string/numeric comparison helpers.

The range is mostly function-aligned after line 8753, but line 8748 begins inside the tail of the prior function. The chunk ends at the close of `__gg__compare_binary_to_string`; any callers and later compare helpers are outside this slice.

## APIs And Entry Points

Externally visible runtime APIs in this chunk include:

- Environment and command-line support: `__gg__accept_envar`, `__gg__set_envar`, `__gg__stash_argc_argv`, `__gg__get_argc`, `__gg__get_argv`, `__gg__get_command_line`, `__gg__set_env_name`, `__gg__get_env_name`, `__gg__get_env_value`, `__gg__set_env_value`, `__gg__set_arg_num`, and `__gg__accept_arg_value`.
- Pointer, allocation, and reference helpers: `__gg__set_pointer`, `__gg__deallocate`, `__gg__allocate`, `__gg__refer_from_string`, and `__gg__refer_from_psz`.
- Character set, collation, and figurative constant helpers: `__gg__alphabet_use`, `__gg__parser_set_conditional`, `__gg__codeset_figurative_constants`, `__gg__get_figconst_data`, and `__gg__fc_char`.
- Dynamic CALL and program registration helpers: `__gg__routine_to_call`, `__gg__set_program_list`, `__gg__function_handle_from_cobpath`, `__gg__just_mangle_name`, `__gg__function_handle_from_literal`, and `__gg__function_handle_from_name`.
- Parameter and numeric conversion helpers: `__gg__fetch_call_by_value_value`, `__gg__assign_value_from_stack`, `__gg__float128_from_location`, `__gg__integer_from_float128`, `__gg__float32_from_int128`, `__gg__float64_from_int128`, `__gg__float128_from_int128`, `__gg__is_float_infinite`, `__gg__float32_from_128`, `__gg__float32_from_64`, `__gg__float64_from_128`, and `__gg__display_int128`.
- COBOL string and table operations: `__gg__unstring`, `__gg__variables_to_init`, `__gg__mirror_range`, `__gg__find_string`, and `__gg__convert`.
- Exception/declarative runtime support: `__gg__to_be_canceled`, `__gg__is_canceled`, `__gg__check_fatal_exception`, `__gg__exception_push`, `__gg__exception_pop`, `__gg__clear_exception`, `__gg__match_exception`, `__gg__set_exception_file`, `__gg__func_exception_location`, `__gg__func_exception_statement`, `__gg__func_exception_status`, `__gg__func_exception_file`, `__gg__set_exception_code`, and `__gg__set_exception_environment`.
- Procedure/module stack helpers: `__gg__pseudo_return_push`, `__gg__pseudo_return_pop`, `__gg__pseudo_return_bookmark`, `__gg__pseudo_return_flush`, `__gg__push_local_variable`, `__gg__pop_local_variables`, `__gg__module_name_push`, `__gg__module_name_pop`, and `__gg__module_name`.
- Utility/debug/comparison helpers: `__gg__adjust_dest_size`, `__gg__adjust_encoding`, `__gg__copy_as_big_endian`, `__gg__sleep`, `__gg__fprintf_stderr`, `__gg__get_file_descriptor`, `__gg__look_at_int128`, `__gg__look_at_pointer`, `__gg__show_int128`, `__gg__compare_string_all`, `__gg__compare_string_1`, `__gg__compare_string_1a`, `__gg__compare_string_1e`, `__gg__compare_string_2`, `__gg__compare_string_2a`, `__gg__compare_string_4`, `__gg__compare_string_4a`, `__gg_compare_string_different`, `__gg__compare_numeric_all`, and `__gg__compare_binary_to_string`.

Important static/local helpers and state carriers include `command_line_plan_b`, `local_ec_type_of`, `match_declarative`, `open_syslog`, `default_exception_handler`, `find_in_dirs`, `get_the_byte`, `convert_for_convert`, the `cbl_enabled_exceptions_t` methods in this chunk, and the static `decode`/`operator<<` for declarative vectors.

## Environment And Command Line Runtime

`__gg__accept_envar` creates a nul-terminated copy of a COBOL field slice, padding with `width_of_utf32` null bytes so multibyte encodings are safe, then delegates to the cross-chunk `accept_envar` helper. `__gg__set_envar` converts name/value fields from their field encodings to `__gg__console_encoding`, trims both through `brute_force_trim`, reports whether the variable previously existed, and updates the process environment with `setenv`.

Command-line APIs share static `stashed_argc` and `stashed_argv`. `__gg__stash_argc_argv` records `main` arguments and attempts to raise the stack limit to 32 MiB with `setrlimit`. If no arguments were stashed, `command_line_plan_b` falls back to `/proc/<pid>/cmdline`, splits the nul-separated buffer by detecting transitions after nul bytes, and reallocates `stashed_argv` to point into a static input buffer.

`__gg__get_argc`, `__gg__get_argv`, and `__gg__get_command_line` convert results into the destination field encoding with `__gg__miconverter`, resize intermediate destinations through `__gg__adjust_dest_size`, and populate with `__gg__field_from_string`. Index arguments are COBOL 1-based and truncated for fractional digits. Out-of-range argument access raises `ec_argument_imp_command_e`.

The later `DISPLAY/ACCEPT UPON/FROM ENVIRONMENT-*` and `ARGUMENT-*` routines use separate static state: `sv_envname` for the current environment variable name and `sv_argument_number` for argument iteration. `__gg__set_env_value` only calls `setenv` if `sv_envname` is non-null, while `__gg__get_env_value` passes `sv_envname` directly to `accept_envar`; callers must ensure the name has been established or rely on `accept_envar` tolerating null.

## Pointers, CALL Resolution, And BY VALUE

`__gg__set_pointer` implements COBOL pointer assignment variants. Source flags distinguish `ADDRESS OF` from pointer-field dereference or null assignment. Target flags distinguish setting the address of a linkage item from storing into a pointer field. A special `FldLiteralN` source path handles default-byte pointer initialization by `memset` over the target capacity.

`__gg__routine_to_call` looks up the list registered for a `program_id` in `accessible_programs` and scans the name table for a mangled-name prefix followed by `.`. `__gg__set_program_list` populates both `accessible_programs` and `accessible_pointers`. `__gg__function_handle_from_literal` and `__gg__function_handle_from_name` first try the registered program pointer table and then fall back to dynamic lookup. Dynamic lookup searches the executable via `dlopen(NULL)`, then every `.so` found in `GCOBOL_LIBRARY_PATH`, then `LD_LIBRARY_PATH`; `find_in_dirs` caches successful unmangled or mangled names in `already_found` and uses `RTLD_LAZY | RTLD_NODELETE`.

`__gg__just_mangle_name` converts a field to console/default source encoding, handles literal and pointer fields specially, and returns only the mangled static buffer. The unmangled buffer is computed but not returned by this API.

`__gg__fetch_call_by_value_value` extracts a stack-passed value based on field type: alphanumeric fields return the first byte, float fields copy raw bytes into an `__int128`, and numeric/index/pointer fields use `__gg__binary_value_from_qualified_field` then drop fractional digits. `__gg__assign_value_from_stack` reverses this for destination fields, aborting on invalid alphanumeric/group/numeric-edited BY VALUE destinations with nonzero capacity, copying float bytes, or calling `__gg__int128_to_field`.

## Alphabet, Encoding, And Figurative Constants

`__gg__alphabet_use` updates global display/national encodings and the current `program_states` collation/low/high runtime values. It initializes a program state on demand if none exists, then handles ASCII-like, EBCDIC, and custom alphabets. ASCII-like and EBCDIC cases choose one-to-one or cross-code-page collation tables depending on the display charmap's EBCDIC likeness; custom alphabets are loaded from `__gg__alphabet_states` and abort if the index is missing.

`__gg__parser_set_conditional` fills an entire field with the encoded character for a parser conditional figurative constant such as space, low/high value, zero, or quote. `__gg__codeset_figurative_constants` refreshes the global low/high/quote data bytes after a codeset change, while `__gg__get_figconst_data` maps a figurative-constant marker in `field->initial` to one of the global figconst data buffers.

`__gg__adjust_encoding` assumes field data is currently in `DEFAULT_SOURCE_ENCODING`, converts it to the field's encoding, resizes intermediates, and copies the converted payload back. This is used by exception/module inquiry functions that first compose ASCII strings in local buffers.

## UNSTRING Control Flow

`__gg__unstring` implements COBOL `UNSTRING` across UTF-32-normalized strings. It reads optional pointer (`id7`) and tally (`id8`) fields, validates that the pointer is at least one and within the input string's character count, and exits early on zero-length input. It converts the sender and all delimiters using `normalize_for_inspect_format_4`, so delimiter matching works by character instead of raw byte position.

Without delimiters, it walks receivers in order, computes a receiver character size from the receiver byte size and sender stride, adjusts separate-sign numeric display receivers by one character, clips to remaining input, converts the selected UTF-32 range back to the sender encoding, and moves it into each receiver.

With delimiters, it repeatedly searches from the current left edge for the leftmost delimiter across all delimiter alternatives. If a delimiter has an `ALL` flag, consecutive delimiter occurrences are collapsed by extending `best_location`. For each receiver, the chunk before the delimiter is moved to identifier-4, the delimiter text is optionally moved to identifier-5 or cleared if not found, and the examined character count is optionally written to identifier-6. The pointer advances only when a delimiter is found. At `done`, tally and pointer fields are updated, and overflow is reported if the input was not fully consumed or the initial pointer was invalid/out of range.

Risks in this routine include dependence on cross-chunk normalization/conversion semantics, repeated conversion allocation through `__gg__iconverter` plus `__gg__memdup`, and subtle size arithmetic when receiver encoding stride differs from sender stride. The no-delimiter branch converts `(right-left)` characters rather than the clipped `id_4_size`, so the move routine must perform correct truncation.

## Exception And Declarative Handling

Cancellation state is a `std::set<size_t>` of function pointers. `__gg__to_be_canceled` inserts nonzero pointers; `__gg__is_canceled` erases and returns whether the pointer was pending.

File status to exception mapping is performed by `local_ec_type_of`, which maps decimal tens of `file_status_t` to broad I/O exception categories. It asserts nonnegative status classes and aborts for status classes above 10.

The declarative matcher builds a `cbl_exception_t` from the raised exception, file id, and file mode, then compares it with `cbl_declarative_t` entries. `match_declarative` permits matches when the exception is enabled or the declarative is USE format 1, checks exception masks through `ec_cmp`, optionally filters by file, and handles format-1 mode matching.

`default_exception_handler` logs to syslog/stderr through `open_syslog`, looks up disposition in `__gg__exception_table`, downgrades some I/O cases to nonfatal/no-op when OPEN/CLOSE or user `FILE STATUS` applies, and aborts for fatal unhandled exceptions. `__gg__check_fatal_exception` is the main post-statement gate: it refreshes `ec_status` if `__gg__match_exception` was not called, clears already-handled statuses, screens out I/O cases handled by `FILE STATUS` or OPEN/CLOSE, ignores disabled non-I/O ECs, and otherwise calls the default handler.

`__gg__exception_push`, `__gg__exception_pop`, and `__gg__clear_exception` preserve/restore `ec_status` around declarative execution and let RESUME mark a fatal EC handled. `__gg__match_exception` scans `declaratives` for the first match, records the handling section in `ec_status`, clears the current global exception code, and writes the matched section index to the supplied COBOL field.

`__gg__set_exception_environment` decodes compiler-supplied packed `uint64_t` arrays into `enabled_ECs` and `declaratives`, caching prior array pointers so repeated calls with the same buffers avoid rebuilding vectors. It resets `__gg__exception_code` to `ec_none_e`.

The exception inquiry functions format last-exception metadata into destination fields: location, statement, status name, and file/status information. `__gg__set_exception_file` raises an exception based on `file->io_status`, suppressing EOF during sort when `sv_suppress_eof_ec` is set. `__gg__set_exception_code` updates both current and last-exception globals, records whether the source was a RAISE statement, and clears file-specific metadata for non-I/O exceptions.

## Procedure, Local Variable, And Module State

Pseudo-return handling uses three vectors: `proc_signatures`, `return_addresses`, and `bookmarks`. Push records a procedure signature and return index and stores the signature in global `__gg__exit_address`. Pop returns the last address index and restores `__gg__exit_address` unless doing so would go below the last bookmark. Bookmark records the current stack depth; flush truncates both stacks back to the bookmark and aborts if no bookmark exists.

Local variable data-pointer restoration uses `lv_variables`, storing the current `__gg__unique_prog_id`, field pointer, and original data pointer. Pop restores all entries for the current program id. This supports linkage/based/local pointer changes whose data pointers must be restored on program exit.

`module_name_stack` stores strings whose first character encodes kind (`M`, `T`, `N`). `__gg__module_name` implements `FUNCTION MODULE-NAME` variants: activating, current, nested, stack, and toplevel. It uses a static reallocating result buffer, copies names without the leading kind marker, and writes a nul-terminated result before converting to the destination encoding.

## Allocation, Initialization, Mirroring, And Sleep

`__gg__variables_to_init` iterates a null-terminated array of field pointers and calls `__gg__initialize_variable_clean`, optionally encoding a default byte in the flag bits.

`__gg__mirror_range` copies initialized row data across OCCURS tables while respecting spans that should be mirrored and nested subtable regions. It memoizes per-table row counts, widths, and spans in static maps keyed by table id. With no spans/subtables it uses doubling `memcpy` to replicate the first row. Otherwise it copies configured spans for each row and recursively mirrors registered subtable spans by consulting the static maps. The routine assumes subtables have already registered their width/row/span metadata; missing metadata aborts.

`__gg__sleep` converts a numeric field to seconds as `double`, raises `ec_continue_less_than_zero` for negative delays and clamps to zero, then uses `nanosleep`.

`__gg__deallocate` frees a based/address-of target's `data` pointer or, for pointer fields, reads the pointed-to address from field storage, frees it, and zeros the pointer slot. `__gg__allocate` supports both allocation for BASED variables and `ALLOCATE CHARACTERS`. It picks fill bytes from explicit initialization/default byte, local/working-storage OPT_INIT bytes, or zero, rounds fractional character counts up to an integer byte count, stores the allocated memory in the based field's `data`, and optionally returns it through a pointer field.

## String Search, Reference, Convert, And Debug Helpers

`__gg__refer_from_string` and `__gg__refer_from_psz` compute encoded string lengths with the field's `charmap_t`, resize intermediate targets, and call `__gg__field_from_string`. Both comments require the input string to already be in the destination field encoding; intermediates require nul-terminated input.

`__gg__find_string` normalizes haystack and needle to UTF-32 using the destination encoding as the comparison encoding, optionally lowercases both with `std::towlower`, supports first/last search direction, and supports an `after` count by skipping that many matches plus one. It writes a 1-based position or zero into the destination numeric field.

`__gg__convert` implements COBOL conversion formats. For hex destinations, it converts input to display or national target encoding and writes two encoded hex digits per target character. For byte destinations, it treats converted CP1252 input as hex nybbles and emits four binary digit characters per nybble. Otherwise it converts directly to the destination encoding. Intermediate destination sizing is adjusted before writes.

`__gg__look_at_int128`, `__gg__look_at_pointer`, and `__gg__show_int128` exist for generated-code debugging. `__gg__display_int128` returns a pointer into a static decimal buffer.

## Floating And Numeric Helpers

`__gg__float128_from_location` reads `_Float32`, `_Float64`, or 16-byte `GCOB_FP128` values based on field capacity. Sixteen-byte values are copied with `memcpy` rather than direct dereference. `__gg__integer_from_float128` rounds the floating value before casting to `__int128`.

`__gg__float32_from_int128`, `__gg__float64_from_int128`, and `__gg__float128_from_int128` read scaled numeric source values through `get_binary_value_local`, divide by the power of ten for fractional digits, and store through `__gg__float128_to_qualified_field`. Only the float32 path checks against approximately `FLT_MAX` and sets `size_error` on overflow. The 128-to-32, 64-to-32, and 128-to-64 conversion helpers similarly return overflow as integer status and avoid writing the destination on overflow.

`__gg__is_float_infinite` classifies 4- and 8-byte floats with `fpclassify`; for 16-byte values it copies into `GCOB_FP128` and compares to `INFINITY`.

## String And Numeric Comparison Helpers

The comparison family implements COBOL padded comparisons across single-byte, 2-byte, and 4-byte character widths.

`__gg__compare_string_all` compares a left string with a repeated right pattern. For stride 1 it uses the active collation via `collated`; for stride 2/4 it compares raw code units. A zero `length_right` would cause modulo-by-zero, so callers must avoid empty ALL patterns.

`__gg__compare_string_1`, `_2`, and `_4` compare same-encoding strings through `collated`, padding the shorter side with the supplied encoded space character. The `_1a`, `_1e`, `_2a`, and `_4a` variants compare raw code-unit order and pad with constant ASCII/EBCDIC space blocks or supplied space characters.

`__gg_compare_string_different` converts the right string into the left encoding, determines stride/space from the left charmap, then dispatches to the same-encoding comparison functions. Its stride-1 path uses `_1a`, so it does raw byte ordering after conversion rather than collation-aware ordering despite the comment mentioning display collation.

`__gg__compare_numeric_all` converts a binary numeric value to an ASCII digit string, optionally using up to 38 digits when the digit count is zero, converts that to the target string encoding, and compares it against a repeated string pattern through `collated`. `__gg__compare_binary_to_string` does the same numeric-to-string conversion and then delegates to the width-specific padded string compare.

## State And Dependencies

This chunk mutates or depends on substantial runtime global state:

- Encoding/collation globals: `__gg__display_encoding`, `__gg__national_encoding`, `__gg__console_encoding`, `__gg__low_value_character`, `__gg__high_value_character`, `__gg__quote_character`, `program_states`, `__gg__alphabet_states`, and collation tables such as `__gg__one_to_one_values`.
- Command/environment state: `stashed_argc`, `stashed_argv`, `sv_envname`, and `sv_argument_number`.
- Dynamic CALL state: `accessible_programs`, `accessible_pointers`, and `already_found`.
- Exception state: `ec_status`, `ec_stack`, `enabled_ECs`, `declaratives`, `last_exception_*`, `sv_from_raise_statement`, `sv_suppress_eof_ec`, `__gg__exception_*`, and file-operation globals.
- Procedure/module/local-variable state: `proc_signatures`, `return_addresses`, `bookmarks`, `__gg__exit_address`, `lv_variables`, `__gg__unique_prog_id`, and `module_name_stack`.
- Allocation/table state: static maps in `__gg__mirror_range`, static buffers in several APIs, and process resources such as environment variables, syslog, stack limit, dynamic libraries, file descriptors, and heap allocations.

Important cross-chunk helper dependencies include `accept_envar`, `brute_force_trim`, `move_string`, `normalize_for_inspect_format_4`, `__gg__iconverter`, `__gg__miconverter`, `__gg__field_from_string`, `get_binary_value_local`, `__gg__binary_value_from_qualified_field`, `__gg__int128_to_field`, `__gg__int128_to_qualified_field`, `__gg__float128_to_qualified_field`, `__gg__initialize_variable_clean`, `mangler_core`, `not_mangled_core`, `exception_raise`, `ec_cmp`, `enabled_exception_match`, `local_ec_type_str`, `cbl_file_mode_str`, `__gg__binary_to_string_ascii`, `collated`, and `__gg__get_charmap`.

## Risks And Edge Cases

- Many routines use static mutable buffers or global vectors/maps without synchronization. Environment handling, dynamic CALL lookup, module stacks, pseudo-return stacks, and comparison formatting are not thread-safe.
- Several string conversions copy `length` bytes after conversion rather than `charsout`/`nbytes` bytes, notably in `__gg__set_envar`, `__gg__set_env_name`, and `__gg__function_handle_from_name`. This assumes converted byte counts match requested input lengths or that converters return compatible buffers.
- Static fixed-size buffers such as 1024-byte mangling/path buffers and 128/512-byte exception buffers can truncate or overflow depending on upstream name/path lengths. Some paths use `strcpy`/`strcat` without bounds checks.
- `__gg__set_pointer` dereferences `source->type` in the non-address target branch even when `source` can be null for `SET ... TO NULL`; this relies on generated calls avoiding that branch with null source or is a null-dereference risk.
- `command_line_plan_b` stores pointers into a static 4096-byte `/proc` buffer and does not append a null `argv` sentinel. It also truncates long command lines at 4096 bytes.
- `__gg__function_handle_from_cobpath` scans every `.so` in search paths and calls `dlopen`; failed or unrelated libraries may have side effects from load attempts. Successful handles are retained with `RTLD_NODELETE`.
- `__gg__mirror_range` depends on call order for subtable metadata and uses static maps keyed by table ids; stale ids or reused ids across programs could produce incorrect mirroring if not managed by generated code.
- Exception handling mixes current exception fields, last-exception fields, `ec_status`, and declarative environment caches. Correctness depends on generated code calling `__gg__set_exception_environment`, `__gg__match_exception`, and `__gg__check_fatal_exception` in the expected order.
- Compare helpers assume nonzero repeated-pattern lengths. Empty `ALL` strings passed to `__gg__compare_string_all` or `__gg__compare_numeric_all` would hit modulo-by-zero.
- `__gg__compare_numeric_all` and `__gg__compare_binary_to_string` appear to initialize `digits` to zero in the "maximum length" path and then loop while `digits > 1`, which never executes from zero. This may be intentional only if `__gg__binary_to_string_ascii` updates through side effects, but as visible here it looks suspicious and needs cross-chunk confirmation.
- Several float helpers use direct `reinterpret_cast` loads/stores for `_Float32` and `_Float64`; unaligned field data would be a portability risk on strict-alignment targets.

## Unresolved Cross-Chunk References

- The function ending at lines 8748-8751 begins before this chunk; its API name and behavior are not fully visible here.
- `accept_envar`, `move_string`, `brute_force_trim`, conversion helpers, UTF-32 normalization, and field move semantics are defined outside this range and are essential to judging truncation, allocation ownership, and embedded-nul behavior.
- The definitions of `program_state`, `ec_status_t`, `cbl_declarative_t`, `cbl_enabled_exceptions_t`, `file_status_t`, `cblc_field_t`, `cblc_file_t`, `charmap_t`, `collated`, and the exception table are outside this chunk.
- Generated compiler-call conventions are needed to know when null `source` is allowed in `__gg__set_pointer`, how `id2`/`id4`/`id5`/`id6` arrays are populated for `UNSTRING`, and whether compare helpers are protected from zero-length patterns.
- Dynamic CALL name mangling depends on `mangler_core` and `not_mangled_core`, both outside this range.
- Allocation/default-byte behavior depends on `__gg__fc_char`, field attributes, and initialization helpers whose broader semantics are partly outside this chunk.

