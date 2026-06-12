# Research: sources/gcc/libiberty/sort.c

## Purpose
Implements `sort_pointers`, a host-portable radix sort for arrays of raw pointer values. The file exists so libiberty and GCC code can sort pointer arrays in linear time without depending on libc `qsort`.

## Important APIs/Data Structures
Primary API: `void sort_pointers (size_t n, void **pointers, void **work)`. Internal working data is a `count[DIGIT_MAX]` frequency table over `unsigned char` digits, plus the caller-supplied `work` array that must be the same length as `pointers`.

## Control Flow
The function first aborts on pointer representations whose byte count would cause an odd number of array swaps, then detects endianness by constructing a synthetic `size_t` value. It walks each pointer byte from least-significant to most-significant, performs a stable counting sort for that byte into `work`, and swaps `pointers`/`work` after each pass. A `UNIT_TEST` block at the bottom can build a stand-alone randomized sorter.

## Dependencies
Includes `config.h`, `libiberty.h`, and `sort.h`, then uses `abort`, `memset`, and standard integer limits. The unit-test path additionally depends on `random`, `printf`, `atoi`, `malloc`, and libiberty allocation macros such as `XNEWVEC`.

## Integration Points
Callers must allocate the temporary `work` buffer and provide raw pointer arrays. Because the routine sorts by machine pointer representation, it is suited to internal address-ordering tasks rather than user-visible semantic ordering.

## Risks
The algorithm assumes pointer bytes can be compared lexicographically once endian order is handled; that is fine for raw address sorting but not for arbitrary object keys. The explicit `abort` on unusual pointer-byte widths is a hard failure rather than a graceful fallback. There is also no protection against `n == 0` with an invalid `work` pointer because the function assumes valid caller-owned storage.

## Test/Build Signals
The file carries its own `#ifdef UNIT_TEST` harness, which prints unsorted and sorted random pointers and returns nonzero if ordering regresses. Outside that mode there is no build rule or dedicated tests in the listed files.
