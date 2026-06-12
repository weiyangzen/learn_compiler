# Research: sources/gcc/libstdc++-v3/scripts/extract_symvers.in

## Purpose
Extracts a normalized symbol-version listing from a shared library, using either a Solaris-specific Perl helper or a `readelf` pipeline on other systems.

## Important APIs/Data Structures
- CLI interface: `extract_symvers shared_lib output_file`.
- Environment normalization: `LC_ALL=C` and `LANG=C`.
- Dispatch variables: `lib`, `output`, `tmp`, and `readelf`.
- Non-Solaris extraction pipeline built from `readelf`, `sed`, `grep`, `awk`, `sort`, and `uniq`.

## Control Flow
The script validates arguments, normalizes locale settings, then branches on `uname -s`. On `SunOS` it invokes `extract_symvers.pl`; otherwise it probes whether `readelf --wide` is supported, dumps `.dynsym`, removes local/undefined/housekeeping symbols, normalizes some type labels, formats the remaining entries with `awk`, and writes the result to a temporary file that is finally renamed to the requested output.

## Dependencies
Depends on a POSIX shell, `uname`, `perl` for Solaris, binutils `readelf` elsewhere, and the standard text-processing tools in the extraction pipeline.

## Integration Points
Acts as the front-end symbol-baseline extractor for libstdc++ shared libraries. The `@glibcxx_srcdir@` substitution ties the Solaris path to the configured source tree.

## Risks
The parser is sensitive to tool output formats, especially `readelf` variants and Solaris tool behavior. Filtering rules intentionally drop some symbols for consistency, so changing symbol policies requires careful coordination with downstream baseline consumers.

## Test/Build Signals
The primary signal is the generated normalized symbol list written to the output file. The Solaris/non-Solaris split is also a strong build portability indicator.
