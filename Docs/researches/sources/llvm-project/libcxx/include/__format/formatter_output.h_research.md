# Research: sources/llvm-project/libcxx/include/__format/formatter_output.h

## Purpose
This header provides low-level output helpers shared by formatter implementations. It centralizes padding calculations, bulk copy/fill/transform operations, Unicode-aware fill handling, string writing, and precision truncation.

## Important APIs/Data Structures
- `__padding_size_result` stores padding before and after a value.
- `__padding_size` computes left, right, or center padding counts.
- `__copy`, `__transform`, and `__fill` use optimized buffer operations when the output iterator targets libc++ format buffers.
- `__write` writes a range or string view with padding.
- `__write_transformed` writes transformed output with padding, used for uppercase hexadecimal.
- `__write_string_no_precision` estimates display width before writing strings without precision.
- `__truncate` trims a string view to a precision measured in estimated column width.

## Control Flow
Formatters compute parsed specs and pass their output ranges to these helpers. Copy/fill/transform helpers detect `__output_buffer` or `__retarget_buffer` iterators and use bulk buffer member functions; otherwise they fall back to ranges algorithms. Padding helpers compute before/after fill counts, then writers emit fill, content, and trailing fill. Unicode fill values may expand to multiple code units for UTF-8 or UTF-16 surrogate pairs. String precision truncation calls the Unicode width estimator and adjusts the view end.

## Dependencies
The file depends on ranges algorithms, bit counting, concepts, format buffers, parser specs, Unicode helpers, iterator traits, pointer traits, and move/unreachable utilities.

## Integration Points
All scalar and string formatters call this layer to write their final output. Tuple/range formatters also use it when applying width to buffered nested output. `formatter_integral.h` uses transformed writes and padding for numeric output.

## Risks
Incorrect width estimation or truncation can split grapheme clusters or misalign Unicode output. Output iterator specialization must remain synchronized with buffer iterator types. Center padding rules and zero-padding exclusion must match the parser's normalized alignment state.

## Test/Build Signals
Tests should cover padding alignments, center rounding, bulk output iterator paths, generic output iterators, Unicode fill characters, UTF-16 surrogate fill on wide builds, string width estimation, precision truncation, transformed uppercase writes, and builds with Unicode disabled.
