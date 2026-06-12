# Research: sources/llvm-project/lld/test/MachO/bp-section-orderer-errs.s

## Purpose
- Regression coverage for basic-block section-ordering diagnostics with linker options `--compression-sort=function`, `--call-graph-profile-sort`, `--check-prefix=COMPRESSION-ERR`, `--bp-compression-sort=function`, `--bp-compression-sort-section=__TEXT*`, `--check-prefix=SECTION-COMPRESSION-ERR`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `%no-fatal-warnings-lld`, `FileCheck`, `%lld`.
- Linker options under test include: `--compression-sort=function`, `--call-graph-profile-sort`, `--check-prefix=COMPRESSION-ERR`, `--bp-compression-sort=function`, `--bp-compression-sort-section=__TEXT*`, `--check-prefix=SECTION-COMPRESSION-ERR`, `--compression-sort=malformed`, `--check-prefix=COMPRESSION-MALFORM`, `--bp-compression-sort=malformed`, `--bp-compression-sort-section=__TEXT*=x`, `--check-prefix=SECTION-LAYOUT-ERR`, `--bp-compression-sort-section=__TEXT*=0=x`, `--check-prefix=SECTION-MATCH-ERR`, `--bp-compression-sort-section=__TEXT*=0=0=0`.
- FileCheck assertion families include: `IRPGO-ERR`, `COMPRESSION-ERR`, `SECTION-COMPRESSION-ERR`, `COMPRESSION-MALFORM`, `SECTION-LAYOUT-ERR`, `SECTION-MATCH-ERR`, `SECTION-EQ-ERR`, `SECTION-GLOB-ERR`, `STARTUP`, `IRPGO-STARTUP`, `STARTUP-COMPRESSION`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `not %no-fatal-warnings-lld -o /dev/null --irpgo-profile-sort %s --call-graph-profile-sort 2>&1 | FileCheck %s --check-prefix=IRPGO-ERR` | `not %no-fatal-warnings-lld -o /dev/null --irpgo-profile-sort=%s --call-graph-profile-sort 2>&1 | FileCheck %s --check-prefix=IRPGO-ERR` | `not %lld -o /dev/null --compression-sort=function --call-graph-profile-sort %s 2>&1 | FileCheck %s --check-prefix=COMPRESSION-ERR` | `not %lld -o /dev/null --bp-compression-sort=function --call-graph-profile-sort %s 2>&1 | FileCheck %s --check-prefix=COMPRESSION-ERR` | ...

## Dependencies
- No explicit lit feature gate appears in this file.
- Requires the lld Mach-O test harness and Darwin-oriented LLVM tools such as `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `llvm-nm`, `yaml2obj`, or `llvm-as` as referenced by RUN lines.

## Integration Points
- Integrates with lld/Mach-O driver and writer behavior: load commands, symbol resolution, stubs/thunks, unwind info, chained fixups, code signing, archives, platform handling, or metadata emission depending on the scenario.
- The checks tie source-level labels and directives to Mach-O sections, bind/rebase streams, symbol tables, load commands, or diagnostics.

## Risks
- Negative assertions depend on preserving both failure mode and diagnostic wording.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `IRPGO-ERR`, `COMPRESSION-ERR`, `SECTION-COMPRESSION-ERR`, `COMPRESSION-MALFORM`, `SECTION-LAYOUT-ERR`, `SECTION-MATCH-ERR`, `SECTION-EQ-ERR`, `SECTION-GLOB-ERR`, `STARTUP`, `IRPGO-STARTUP`.
- The test includes expected-failure coverage through `not`, so a successful command can indicate a regression.
