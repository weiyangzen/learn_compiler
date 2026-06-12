# Research: sources/llvm-project/lld/test/MachO/lc-linker-option.ll

## Purpose
This file is a Mach-O lld lit test for general LC_LINKER_OPTION autolinking for libraries, frameworks, invalid options, and archive framework lifetime regressions. It carries embedded fixtures so the scenario is reproducible without reaching outside the listed test body.

## Important APIs and Data Structures
LLVM IR modules and bitcode objects are the primary data structures; the test drives full LTO or ThinLTO through `llvm-as`, `opt`, `llc`, and `%lld`. The relevant structures are Mach-O load commands such as `LC_BUILD_VERSION`, `LC_LOAD_DYLIB`, `LC_LINKER_OPTION`, export tries, and platform version records. Representative symbols: `__CFBigNumGetInt128`, `_CFBigNumGetInt128`, `__cxa_allocate_exception`, `_OBJC_CLASS_$_TestClass`, `__TEXT`, `__text`, `_main`, `__mh_execute_header`, `__DATA`, `__objc_data`. Representative sections or Mach-O names: `__CFBigNumGetInt128`, `__cxa_allocate_exception`, `__TEXT`, `__text`, `__mh_execute_header`, `__DATA`, `__objc_data`, `__SomeUndefinedSymbol`.

## Control Flow
The test begins by splitting embedded fixtures into a temporary directory, keeping object, archive, dylib, and text-list inputs deterministic. LLVM IR fixtures are converted to bitcode, ThinLTO summary objects, or native objects before the link step. Archive members are packed with `llvm-ar` to test lazy extraction and archive-search behavior. Negative invocations are wrapped in `not` and pipe stderr to `FileCheck` so the expected failure mode is part of the contract. The produced Mach-O is inspected with object tools rather than executed, making binary layout and metadata the observable behavior. FileCheck prefixes drive separate assertions: `FRAME`, `NO-AUTOLINK`, `LIB`, `LIB2`, `INVALID`, `SYMS`, `SYMS-ALL-LOAD`, `SYMS-FORCE-LOAD`, `SYMS-OBJC-LOAD`, `SYMS-NO-FOO`.

## Dependencies
Tool dependencies visible in the file include `split-file`, `llvm-as`, `llvm-otool`, `FileCheck`, `not`, `llc`, `llvm-ar`, `llvm-objdump`. Lit feature constraints include `x86`. Embedded split-file fixtures include `framework.ll`, `l.ll`, `invalid.ll`, `load-framework-foo.ll`, `load-missing.ll`, `load-framework-undefined-symbol.ll`, `load-framework-twice.ll`, `load-library-foo.ll`, `main.ll`, `foo.ll`.

## Integration Points
The file integrates command-line parsing with Mach-O load-command synthesis and object-tool inspection. It guards the ABI-visible metadata consumed by dyld, otool, objdump, and downstream Apple-platform tooling.

## Risks
Load-command tests depend on stable command ordering, exact platform-version encoding, and object-tool formatting. The large number of RUN lines means a single fixture change can affect several independent assertions in one file.

## Test and Build Signals
The file contains 261 lines and 54 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `FRAME`, `NO-AUTOLINK`, `LIB`, `LIB2`, `INVALID`, `SYMS`, `SYMS-ALL-LOAD`, `SYMS-FORCE-LOAD`, `SYMS-OBJC-LOAD`, `SYMS-NO-FOO`, `MISSING-AUTO-LINK`, `UNDEFINED-SYMBOL,MISSING-AUTO-LINK`. It only runs when lit features match `x86`. Build signals come from assembling or optimizing LLVM IR and then linking through `%lld` or `ld.lld`.
