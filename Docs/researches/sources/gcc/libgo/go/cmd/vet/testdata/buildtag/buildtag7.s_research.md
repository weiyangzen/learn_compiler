# Research: sources/gcc/libgo/go/cmd/vet/testdata/buildtag/buildtag7.s

## Purpose
Build-tag parser fixture that combines legacy and `//go:build` directives in an order that would fail assembly but should still be tolerated by the parser test.

## Important APIs/Data Structures
Important structures here are assembler directives such as `#include "go_asm.h"` and build tags, build constraints // +build ignore, //go:build no, and comment-embedded expectations descriptive comments about parser behavior. These fixtures encode expectations directly in source comments instead of separate golden files.

## Control Flow
The file does not declare executable assembly text blocks and carries build constraints // +build ignore, //go:build no.

## Dependencies
The file depends on the Go assembler syntax, vet's assembly or build-tag test harness, and architecture-specific assumptions such as amd64 frame layout or legacy `+build` parsing rules. It also depends on `go_asm.h` being a recognizable include marker.

## Integration Points
This fixture integrates with `cmd/vet` testdata: `asm1.s` is consumed by assembly argument-size checks, while the `buildtag` files probe how vet treats build directives in assembly sources that it intentionally does not fully parse.

## Risks
The main risk is brittleness around exact diagnostic strings, architecture rules, and evolving build-tag semantics. In the build-tag fixtures there is an additional risk that parser behavior and assembler behavior intentionally diverge, which can make failures non-obvious.

## Test/Build Signals
Signals include the explicit build tags // +build ignore, //go:build no, the presence of 0 `TEXT` directives, and comments documenting that successful behavior is to tolerate the unusual tag placement.
