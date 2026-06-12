# Research: sources/gcc/libiberty/make-relative-prefix.c

## Purpose
Computes relocatable install prefixes by expressing one prefix relative to the discovered executable location.

## Important APIs/Data Structures
Exports `make_relative_prefix` and `make_relative_prefix_ignore_links`. Internal helpers include `split_directories`, `free_split_directories`, and `make_relative_prefix_1`, which manipulates arrays of directory-component strings.

## Control Flow
The main worker optionally searches `PATH` for `progname`, optionally canonicalizes it with `lrealpath`, splits program/bin/prefix paths into directory arrays, finds the common directory prefix between `bin_prefix` and `prefix`, then constructs a result from the executable directory plus enough `..` segments to reach the target prefix. Failure at any stage yields `NULL`.

## Dependencies
Depends on `lbasename`, `lrealpath`, environment access, `access`, `stat`, allocation helpers, and platform-specific separator macros.

## Integration Points
This is intended for relocatable toolchain installations where binaries must infer related resource directories after being moved.

## Risks
The logic is string/path based and can fail on unusual mount layouts, missing `PATH` entries, or non-overlapping prefixes. It also assumes separator and executable-suffix rules from compile-time host configuration.

## Test/Build Signals
No embedded tests are present. Good validation should cover canonicalized vs. non-canonicalized paths, PATH search resolution, and DOS/Unix separator behavior.
