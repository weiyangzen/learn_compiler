# Research: sources/gcc/libstdc++-v3/testsuite/util/testsuite_abi.cc

## Purpose
Implements the libstdc++ ABI comparison engine used to parse exported-symbol listings, classify version compatibility, compare baseline and current symbol sets, and demangle mangled names for diagnostics.

## Important APIs/Data Structures
- `symbol::init(string&)` parses one input line into `type`, `size`, `name`, `raw_name`, `version_name`, and `demangled_name`.
- `symbol::print()` reports symbol metadata for diagnostics.
- `check_version(symbol&, bool added)` validates version names against a hardcoded allowlist and special rules for new symbols, long-double compatibility, and IEEE128 naming.
- `check_compatible(symbol&, symbol&, bool verbose)` compares type, name, size, and version compatibility.
- `create_symbols(const char* file)` loads a file into an `unordered_map<string, symbol>`.
- `compare_symbols(...)` is the main diff engine, classifying added, missing, undesignated, and incompatible symbols.
- `demangle(const std::string&)` wraps `abi::__cxa_demangle`.

## Control Flow
- Parsing starts with `create_symbols`, which reads each line, constructs a `symbol`, and stores it by unversioned mangled name.
- `compare_symbols` loads both baseline and test symbol maps, detects whether long-double or IEEE128 compatibility versions are present, and partitions names into shared, missing, and added sets.
- Missing baseline symbols become incompatible subtractions; shared symbols are checked pairwise with `check_compatible`; added symbols are either accepted, marked undesignated, or flagged incompatible based on type and version policy.
- Verbose mode prints detailed categorized dumps, and all modes print a final ABI summary.

## Dependencies
- `testsuite_abi.h` for the `symbol` type and exported declarations.
- Standard streams, file I/O, algorithms, and `cxxabi` demangling support.

## Integration Points
- Called by the CLI front-end in `testsuite_abi_check.cc` and the standalone `main` in `testsuite_abi.cc`'s companion file.
- Consumes symbol-list files generated externally, described in help text as output from `extract_symvers`.
- Encapsulates libstdc++-specific ABI policy through hardcoded accepted version labels and special-case symbol handling.

## Risks
- Version policy is hardcoded and must be updated manually as new GLIBCXX or CXXABI versions are introduced.
- Symbol parsing assumes a specific colon-separated input format; format drift in `extract_symvers` would break parsing.
- The file mixes parsing, policy, diffing, printing, and demangling in one implementation unit, which raises maintenance cost.

## Test/Build Signals
- Runtime output includes a clear ABI summary and optional verbose diagnostics.
- Returns success only when there are no missing or incompatible symbols.
- Practical validation depends on feeding real baseline/current symbol files; there are no unit tests in the visible subset.
