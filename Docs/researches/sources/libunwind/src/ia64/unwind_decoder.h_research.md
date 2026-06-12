# Research: sources/libunwind/src/ia64/unwind_decoder.h

## Purpose
- This header is the generic IA-64 unwind bytecode decoder shared across consumers such as libunwind, the Linux kernel, and objdump-style tools.
- It provides the common descriptor-decoding engine while requiring the includer to supply architecture- or tool-specific action macros.

## Important APIs/Data Structures
- Important helper functions include `unw_decode_uleb128()` and a long set of descriptor decoders such as `unw_decode_x1()` through `unw_decode_x4()`, `unw_decode_r1()` through the other region/prologue/body decoders, and the final dispatcher type `unw_decoder`.
- The header's main API is really its macro contract: the includer must define `UNW_REG_*` identifiers and a large family of `UNW_DEC_*` action macros before inclusion.

## Control Flow
- The decoder reads unwind opcodes and ULEB128 operands from a byte stream, then translates each descriptor into a call to the includer's action macros rather than hard-coding any one backend behavior.
- That structure lets different consumers reuse the same bytecode grammar while building completely different outputs, such as state-record mutations in libunwind or reporting/validation logic elsewhere.

## Dependencies
- The header depends on the includer supplying an unsigned-word type, register-name constants, and the full set of `UNW_DEC_*` macro hooks listed in its introductory contract.
- Because it is shared with non-libunwind consumers, it intentionally avoids backend-specific data structures outside the macro arguments.

## Integration Points
- In this code subset, `Gparser.c` integrates the header by mapping each `UNW_DEC_*` macro to a state-record update helper, turning raw unwind bytecode into actionable unwind state.
- The header is also documented as a synchronized copy shared with other projects, so it sits at the boundary between libunwind internals and a broader IA-64 unwind ecosystem.

## Risks
- The macro-driven design is powerful but brittle: a missing or semantically wrong macro definition in the includer can compile yet implement the bytecode incorrectly.
- Because the header encodes the IA-64 unwind grammar itself, any drift from the architecture specification or from the synchronized external copies can create hard-to-trace incompatibilities.

## Test/Build Signals
- The build signal is successful inclusion after all required macros are defined, especially in `Gparser.c` where nearly the full contract is exercised.
- A runtime signal is correct interpretation of IA-64 unwind descriptors across many procedures; there are no standalone tests inside the header.
