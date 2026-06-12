# Research: sources/linux/scripts/checkstack.pl

## Purpose

`checkstack.pl` reports functions with large static stack usage by scanning disassembly text, normally from `objdump -d vmlinux`. It is an architecture-aware text analyzer: for each supported architecture it recognizes stack-pointer adjustment instructions, sums the stack growth within a function, and prints functions whose total exceeds a configurable threshold.

The default threshold is 512 bytes. The script does not prove stack safety; it surfaces likely "stack hogs" for human inspection.

## Important APIs/Data Structures

- CLI arguments: optional `[arch] [min_stack]`. If `arch` is omitted, the script uses `uname -m`; if `min_stack` is omitted or not numeric, it uses `512`.
- Architecture regexes:
  - `$re` matches static stack growth instructions and captures the size.
  - `$dre` optionally matches dynamic stack reductions for architectures where those patterns are recognized.
  - `$sub` optionally points to architecture-specific supplemental handling.
- Function/file detection:
  - `$funcre` matches objdump function headers like `<function>:` and captures the function name.
  - A separate `file format` match extracts the object filename and strips path and `.ko`.
- Accumulation state: `$func`, `$file`, `$total_size`, `$addr`, and `$intro` track the current function and its formatted output prefix.
- Result list: `@stack` stores formatted lines for functions above the threshold.
- ARM-specific helper: `arm_push_handling()` detects `push {... fp, ip, lr, pc}` patterns and estimates stack usage by counting pushed registers.
- Sorting helper: `sort_lines()` orders output by descending byte count, then function name.

## Control Flow

Startup selects an architecture and builds regexes for that target. Supported patterns include x86/i386, arm, arm64/aarch64, m68k, mips/mips64, nios2, openrisc, parisc, powerpc/ppc64 variants, s390/s390x, sparc/sparc64, riscv/riscv64, and loongarch variants. Unknown architectures print an error and exit.

The main loop reads disassembly from standard input. When a function header is seen, the script first emits the previous function if its accumulated stack size exceeds `$min_stack`, then resets the total for the new function and builds an aligned prefix containing address, function, and object file.

For each instruction line, the script checks the selected stack-growth regex. Captured sizes are converted from hex when needed, adjusted for large negative-looking encoded values, and ignored if implausibly huge. Dynamic-stack regex matches and architecture-specific subroutine matches are added into the same total.

After input ends, the final function is emitted if above threshold. All collected lines are sorted by size descending before printing.

## Dependencies

- Perl with `strict`.
- Standard input must be objdump-like disassembly with recognizable function headers and architecture-specific instruction formatting.
- Optional external caller convention: the source comment and kernel `Makefile` expect usage through `objdump -d vmlinux | scripts/checkstack.pl [arch] [min_stack]`.
- Architecture naming depends on either the user-supplied first argument or `uname -m`.

## Integration Points

- Kernel top-level `Makefile` exposes a `checkstack` target that pipes an objdump command into this script and passes `CHECKSTACK_ARCH` plus `MINSTACKSIZE`.
- Kernel submission documentation references `make checkstack` as a pre-submission signal for stack usage.
- Toolchain integration is indirect: the script depends on the syntax emitted by the chosen objdump for the selected architecture.

## Risks

- Regexes are brittle against objdump syntax changes, assembler formatting differences, aliases, or architecture revisions.
- Stack usage is accumulated from textual stack-pointer adjustments, not from compiler debug metadata, so unusual prologues/epilogues or multiple stack adjustments can be overcounted or undercounted.
- Dynamic stack usage is only partially modeled for selected architectures.
- ARM push handling is a narrow heuristic tied to one push pattern and frame-pointer assumptions.
- The script reports only functions above the threshold and does not distinguish unavoidable stack use from actionable problems.
- Missing or incorrect object-file lines can leave report prefixes with incomplete file context.

## Test/Build Signals

- A successful run prints sorted high-stack functions and exits normally.
- The absence of output means no parsed function exceeded the threshold, or parsing failed to recognize relevant stack adjustments.
- `make checkstack` is the main build-facing entry point.
- Useful focused tests can feed small synthetic objdump snippets for each architecture regex and verify captured byte counts and sort order.
