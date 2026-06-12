# Research: sources/llvm-project/libcxx/include/__format/buffer.h

## Purpose

`buffer.h` implements libc++ internal output buffering for `<format>`. It type-erases formatting writes behind `__output_buffer`, chooses efficient storage for different output iterators, limits output for `format_to_n`, counts output for `formatted_size`, and provides a retarget buffer for range formatting.

## Important APIs and Data Structures

- `__max_output_size` tracks a write limit and the total number of code units that would have been written.
- `template<__fmt_char_type _CharT> class __output_buffer` provides `push_back`, `__copy`, `__transform`, `__fill`, and `__make_output_iterator`.
- `__insertable`, `__back_insert_iterator_container`, and `__buffer_selector` select optimized output strategies.
- `__allocating_buffer` uses a 256-code-unit small buffer and grows dynamically.
- `__direct_iterator_buffer` writes directly to raw or wrapped character pointers.
- `__container_inserter_buffer` batches writes into insertable back-inserter containers.
- `__iterator_buffer` accumulates then copies into a general output iterator.
- `__format_to_n_buffer` and `__formatted_size_buffer` implement output limiting and counting.
- `__retarget_buffer` owns dynamic character storage and exposes an output iterator for formatting into temporary storage.

## Control Flow

Formatting code obtains a back-insert iterator from a buffer and writes characters through `push_back` or bulk helpers. `__output_buffer` calls a subclass-supplied `__prepare_write` function when capacity is insufficient. Fixed buffers flush to their destination; dynamic buffers allocate larger storage and move existing content. If `__max_output_size` is present, every write request is counted while only the permitted prefix reaches the buffer.

`__buffer_selector` chooses direct pointer output, optimized container insertion, or general iterator buffering. `format_to_n` wraps the chosen buffer with a limiter and returns both the final iterator and total requested size. `formatted_size` uses a zero-capacity counting buffer. `__retarget_buffer` is separate because range formatting sometimes needs a temporary string-like target without depending on vector formatters.

## Dependencies

The header depends on format character concepts, insertable opt-in, `format_to_n_result`, iterator traits, allocation helpers, uninitialized algorithms, exception guards, string views, and algorithms for copy, fill, transform, min/max, and ranges copy.

## Integration Points

This is a core backend for `std::format`, `format_to`, `format_to_n`, `formatted_size`, and range formatting internals. It integrates with `back_insert_iterator`, raw character pointer output, libc++ wrapped iterators, and containers that opt into `__enable_insertable`.

## Risks

Capacity invariants are strict: `push_back` assumes space for at least one code unit unless output is completely suppressed. Direct iterator buffering pretends to have infinite capacity and throws on unexpected growth. Bulk writes must handle `char` to `wchar_t`-family conversions through assignment. Retarget growth must correctly construct, move, destroy, and deallocate character storage.

## Test/Build Signals

Signals include correct results from `format_to_n` length counting, `formatted_size` without writes, direct pointer output, back-inserter container batching, arbitrary output iterator copying, wide-character formatting when enabled, large output triggering growth, and sanitizer-clean retarget-buffer allocation/destruction.
