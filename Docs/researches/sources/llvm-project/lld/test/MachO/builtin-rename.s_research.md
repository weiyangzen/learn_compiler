# Research: sources/llvm-project/lld/test/MachO/builtin-rename.s

## Purpose
- Regression coverage for builtin symbol rename handling with linker options `-lSystem`, `-no_data_const`, `-no_pie`, `-platform_version`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `split-file`, `llvm-mc`, `%lld`, `llvm-objdump`, `\`, `FileCheck`, `llvm-otool`, `llvm-readobj`.
- Linker options under test include: `-lSystem`, `-no_data_const`, `-no_pie`, `-platform_version`.
- Source-level symbols/directives include: `.global __DATA__auth_got`, `__DATA__auth_got`, `.global __DATA__auth_ptr`, `__DATA__auth_ptr`, `.global __DATA__nl_symbol_ptr`, `__DATA__nl_symbol_ptr`, `.global __DATA__const`, `__DATA__const`, `.global __DATA__cfstring`, `__DATA__cfstring`.
- Section or segment structures referenced include: `.section __DATA,__auth_got`, `.section __DATA,__auth_ptr`, `.section __DATA,__nl_symbol_ptr`, `.section __DATA,__const`, `.section __DATA,__cfstring`, `.section __DATA,__mod_init_func,mod_init_funcs`, `.section __DATA,__mod_term_func,mod_term_funcs`, `.section __DATA,__objc_classlist`.
- FileCheck assertion families include: `CHECK`, `YDATA`, `NDATA`, `FLAGS`, `SYNTH`, `CHECK-LABEL`, `CHECK-DAG`, `NDATA-DAG`, `YDATA-DAG`, `FLAGS-LABEL`, `FLAGS-NEXT`, `SYNTH-NEXT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t; split-file %s %t` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin \` | `%t/main.s -o %t/main.o` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin \` | ...

## Dependencies
- Lit feature gates: `# REQUIRES: x86`.
- Requires the lld Mach-O test harness and Darwin-oriented LLVM tools such as `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `llvm-nm`, `yaml2obj`, or `llvm-as` as referenced by RUN lines.

## Integration Points
- Integrates with lld/Mach-O driver and writer behavior: load commands, symbol resolution, stubs/thunks, unwind info, chained fixups, code signing, archives, platform handling, or metadata emission depending on the scenario.
- The checks tie source-level labels and directives to Mach-O sections, bind/rebase streams, symbol tables, load commands, or diagnostics.

## Risks
- Exact offsets, instruction spellings, section order, or encoded bytes may be intentionally fixed; unrelated layout changes can require precise check updates.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `CHECK`, `YDATA`, `NDATA`, `FLAGS`, `SYNTH`, `CHECK-LABEL`, `CHECK-DAG`, `NDATA-DAG`, `YDATA-DAG`, `FLAGS-LABEL`.
