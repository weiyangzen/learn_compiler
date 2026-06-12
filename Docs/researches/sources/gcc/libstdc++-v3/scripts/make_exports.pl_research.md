# Research: sources/gcc/libstdc++-v3/scripts/make_exports.pl

## Purpose
Builds a Darwin-style exported-symbol list from a GNU version script plus compiled library objects. It is the bridge that lets libstdc++ reuse version-script intent on platforms that need an explicit exports file.

## Important APIs/data structures
- Perl arrays `@globs`, `@cxx_globs`, and `@ignored` capture export patterns from the version script.
- `IPC::Open2` connects to `c++filt -_` so mangled names can be matched against `extern "C++"` patterns.
- `%export_hash` stores the final selected symbols.
- `NM_FOR_TARGET` can override the `nm` binary.

## Control flow
- Reads the version script first and classifies lines into global patterns, ignored local patterns, and demangled C++ patterns.
- Converts shell-style globs into regex fragments and folds them into two large regular expressions for performance.
- Runs `nm -P` across the provided library/object inputs, skips undefined/local symbols, and strips `.eh` suffixes before matching.
- Accepts symbols either by direct mangled-name regex match or by demangling and matching the C++ regex.
- Filters out Darwin-problematic construction vtables before export generation.
- Prints a generated-file banner and then one export symbol per line.

## Dependencies
- Perl core modules plus `c++filt` and a POSIX-style `nm`.
- Assumes target symbol names use a leading underscore, which is platform-sensitive.

## Integration points
- `src/Makefile.am` and `src/Makefile.in` invoke this script to generate `libstdc++-symbols.explist` when `ENABLE_SYMVERS_DARWIN` is active.
- Consumes `libstdc++-symbols.ver` plus compiled `.o` or `.a` inputs from the libstdc++ link.

## Risks
- The version-script parser handles only a restricted grammar and deliberately dies on unfamiliar constructs.
- Regex conversion is simplistic; unusual glob text can behave differently from GNU ld semantics.
- The demangling path depends on `c++filt` I/O and can become a bottleneck or failure point in toolchain-porting scenarios.

## Test/build signals
- Strong build signal: `src/Makefile.am` wires the script into Darwin symbol export generation.
- Failure modes are visible at build time because missing or malformed export lists break shared-library linking on Darwin targets.
