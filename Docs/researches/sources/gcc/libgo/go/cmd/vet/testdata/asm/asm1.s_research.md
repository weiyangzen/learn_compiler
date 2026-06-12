# Research: sources/gcc/libgo/go/cmd/vet/testdata/asm/asm1.s

## Purpose
Assembly analyzer fixture that encodes valid and invalid argument/frame references for vet on amd64.

## Important APIs/Data Structures
Important structures here are assembler directives such as TEXT ·arg1(SB),0,$0-2, TEXT ·cpx(SB),0,$0-24, build constraints //go:build amd64, // +build amd64, and comment-embedded expectations MOVW	x+0(FP), AX // ERROR "\[amd64\] arg1: invalid MOVW of x\+0\(FP\); int8 is 1-byte value", MOVO	x+0(FP), X0 // ERROR "\[amd64\] cpx: invalid MOVO of x\+0\(FP\); complex64 is 8-byte value containing x_real\+0\(FP\) and x_imag\+4\(FP\)", MOVSD	y+8(FP), X0 // ERROR "\[amd64\] cpx: invalid MOVSD of y\+8\(FP\); complex128 is 16-byte value containing y_real\+8\(FP\) and y_imag\+16\(FP\)". These fixtures encode expectations directly in source comments instead of separate golden files.

## Control Flow
The file declares 2 assembly entry points and carries build constraints //go:build amd64, // +build amd64. Inline `ERROR` comments annotate the diagnostics the vet test expects for 3 instructions.

## Dependencies
The file depends on the Go assembler syntax, vet's assembly or build-tag test harness, and architecture-specific assumptions such as amd64 frame layout or legacy `+build` parsing rules. 

## Integration Points
This fixture integrates with `cmd/vet` testdata: `asm1.s` is consumed by assembly argument-size checks, while the `buildtag` files probe how vet treats build directives in assembly sources that it intentionally does not fully parse.

## Risks
The main risk is brittleness around exact diagnostic strings, architecture rules, and evolving build-tag semantics. In the build-tag fixtures there is an additional risk that parser behavior and assembler behavior intentionally diverge, which can make failures non-obvious.

## Test/Build Signals
Signals include the explicit build tags //go:build amd64, // +build amd64, the presence of 2 `TEXT` directives, and embedded `ERROR` comments that act as golden diagnostics.
