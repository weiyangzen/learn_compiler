# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/divdf3vfp.S

**Purpose:** Implements VFP double division helper.
**Important APIs/data structures:** Exports `__divdf3vfp`; uses VFP registers `d0/d1` for hard-float or `d6/d7/d5` plus GPR moves otherwise.
**Control flow:** Moves operands as needed, executes `vdiv.f64`, moves the result back for non-hard-float ABI, and returns.
**Dependencies:** Includes `../assembly.h`; requires VFP double-precision support.
**Integration points:** Target-specific fast helper for ARM VFP-compatible double division.
**Risks:** ABI marshaling is the main risk; arithmetic semantics are delegated to VFP hardware.
**Test/build signals:** Build and run under hard-float and non-hard-float calling conventions.
