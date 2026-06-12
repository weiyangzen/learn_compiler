# Research: sources/linux/scripts/decodecode

## Purpose
`decodecode` disassembles the `Code:` byte dump from Linux oops reports and marks the trapping instruction. It also prints a second disassembly starting at the faulting instruction.

## Important APIs/Data Structures
Helpers include `cleanup()`, `die()`, `disas()`, `get_substr_opcode_bytes_num()`, and `get_faultlinenum()`. Temporary files are based on `mktemp` root `$T`. Key environment inputs are `ARCH`, `CROSS_COMPILE`, `AFLAGS`, and `PC`.

## Control Flow
The script reads stdin until it finds a `Code:` line and continuation hex dump lines. It determines opcode width, infers `ARCH` for some host architectures, builds a temporary assembly file using `.byte`, `.2byte`, `.4byte`, or `.inst`, assembles and objdumps it, finds the instruction corresponding to `<...>` or `(...)` marker bytes, and emits annotated disassembly.

## Dependencies
It depends on Bash, assembler, objdump, strip, grep, sed, cut, expr, mktemp, and architecture-specific binutils behavior. It uses `${CROSS_COMPILE}` prefixes and optional `AFLAGS`.

## Integration Points
It is called directly by developers or indirectly from `decode_stacktrace.sh` when a trace line contains `Code:`. Architecture handling includes ARM Thumb forcing, arm64 instruction directives, RISC-V no-alias disassembly, and LoongArch stripping.

## Risks
Instruction width inference assumes the first space-separated token length maps to byte, halfword, or word data. Some architectures or mixed-width streams may be decoded incorrectly. Temporary assembly relies on host/binutils accepting the selected directive. Unquoted variable usage is typical shell style and requires sane temporary paths and environment values.

## Test/Build Signals
Signals include the original `Code:` line, an `All code` section with one line marked `<-- trapping instruction>`, and a `Code starting with the faulting instruction` section. Tests should cover no marker, angle and parenthesis markers, `PC` adjusted VMA, ARM Thumb, arm64, RISC-V, and absent `Code:` input.
