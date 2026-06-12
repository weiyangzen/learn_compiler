# Research: sources/llvm-project/libc/include/regex.yaml

## Purpose
- Describes the generated public-header contract for `regex.h` in LLVM libc's header specification layer.
- Acts as declarative input for header generation: it lists visible macros, exported types, functions, objects, standards metadata, and optional guards instead of implementing runtime behavior.

## Important APIs/Data Structures
- Macros exported or re-exported include: `REG_EXTENDED`, `REG_ICASE`, `REG_NOSUB`, `REG_NEWLINE`, `REG_NOTBOL`, `REG_NOTEOL`, `REG_NOMATCH`, `REG_BADPAT`, `REG_ECOLLATE`, `REG_ECTYPE`, `REG_EESCAPE`, `REG_ESUBREG`, `REG_EBRACK`, `REG_EPAREN`, `REG_EBRACE`, `REG_BADBR`, `REG_ERANGE`, `REG_ESPACE`, `REG_BADRPT`.
- Types named by this header spec include: `regex_t`, `regmatch_t`, `regoff_t`.
- Function declarations include: `regcomp`, `regexec`, `regerror`, `regfree`.
- Header-level standards metadata: `posix`.

## Control Flow
- There is no executable control flow; consumers load this YAML as data during LLVM libc header generation.
- Generation proceeds from the top-level header name through macro/type/function lists, applying per-declaration standards and guard metadata when emitting C declarations.

## Dependencies
- Macro provider headers: `regex-macros.h`.
- Named type entries resolve to matching files under the LLVM libc type include directory during generation.
- The file depends on the generator's YAML schema for keys such as `header`, `macros`, `types`, `functions`, `standards`, and `guard`.

## Integration Points
- Feeds the generated `regex.h` public interface rather than a private implementation file.
- Links the libc API surface to type fragments in `llvm-libc-types` and macro fragments in `llvm-libc-macros`.
- Downstream tests and builds exercise it by generating headers and compiling code that includes the resulting public header.

## Risks
- A misspelled type, macro, guard, or function signature can generate an installed header that fails to compile or silently diverges from the C/POSIX ABI.
- Because this is declarative data, schema drift is easy to miss until the header-generation step runs.
- Conditional declarations must match feature-test and target support; incorrect guards can expose unsupported APIs.

## Test/Build Signals
- Useful signals are successful libc header generation, syntax-checking of the generated header, and compile tests that include it from C and C++ translation units.
- ABI-sensitive entries should be checked by tests that use the declared types and call prototypes, not just by YAML parsing.
- Changes in this file should be validated with the LLVM libc build target that regenerates or installs public headers.
