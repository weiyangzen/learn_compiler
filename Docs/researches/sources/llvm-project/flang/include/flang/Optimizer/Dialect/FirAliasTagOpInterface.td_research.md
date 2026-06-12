# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/FirAliasTagOpInterface.td

## Purpose
This TableGen file defines `FirAliasTagOpInterface`, the FIR operation interface for memory operations that carry alias-analysis metadata. It is narrower than MLIR LLVM alias-analysis interfaces because it only models TBAA metadata.

## Important APIs/Data Structures
- `FirAliasTagOpInterface` is an `OpInterface` in C++ namespace `::fir`.
- `getTBAATagsOrNull()` returns the operation's `tbaa` array attribute or null using the concrete op's `getTbaaAttr()` default implementation.
- `setTBAATags(mlir::ArrayAttr attr)` writes the `tbaa` attribute using `setTbaaAttr`.
- `getAccessedOperands()` returns the pointer operands accessed by the operation; the default implementation returns `{op.getMemref()}`.
- The interface verifier delegates to `detail::verifyFirAliasTagOpInterface($_op)`.

## Control Flow
The generated methods are simple interface dispatch wrappers. By default, they cast the interface owner to the concrete op and call concrete accessor methods expected to exist on that op. Verification is centralized in the C++ detail verifier.

## Dependencies
It includes `mlir/IR/Interfaces.td`. The default implementations assume concrete operations expose `getTbaaAttr`, `setTbaaAttr`, and `getMemref`. The paired header declares the verifier and includes the generated `.h.inc` output.

## Integration Points
FIR memory operations attach this interface when they need alias metadata. Alias-analysis passes, metadata propagation, and lowering can query TBAA tags and accessed operands through a uniform interface instead of depending on each operation's spelling.

## Risks
Default implementations are convention-based; attaching the interface to an operation without the expected `tbaa` attribute or `memref` accessor will break generated C++ compilation or verification. Since only TBAA is modeled, future alias metadata kinds require explicit extension. The verifier must reject malformed tags without blocking valid empty or absent metadata.

## Test/Build Signals
The main build signal is successful generation of `FirAliasTagOpInterface.h.inc` and successful compilation of interface users. Behavioral tests should cover parsing/verifying operations with valid and invalid `tbaa` arrays, interface-based metadata updates, and alias-analysis consumers that query `getAccessedOperands()`.
