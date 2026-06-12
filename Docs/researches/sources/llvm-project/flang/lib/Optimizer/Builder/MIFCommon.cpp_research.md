# Research: sources/llvm-project/flang/lib/Optimizer/Builder/MIFCommon.cpp

## Purpose

This file provides a MIF utility, `mif::getFullUniqName`, that recovers a stable Fortran unique name from a chain of FIR/HLFIR address-producing operations. It is used when MIF-related lowering needs to relate a value back to a declared entity or component path.

## Important APIs/data structures

The exported API is `std::string mif::getFullUniqName(mlir::Value addr)`. It recognizes `hlfir::DesignateOp`, `hlfir::DeclareOp`, `fir::DeclareOp`, `fir::LoadOp`, `fir::BoxAddrOp`, `fir::ReboxOp`, `fir::EmboxOp`, `fir::EmboxCharOp`, and `fir::CoordinateOp`. For record component selection through `fir::CoordinateOp`, it uses `fir::getFortranElementType`, `fir::RecordType`, field indices, and `llvm::TypeSwitch<fir::IntOrValue>`.

## Control flow

The function starts from the defining op of the input value and recursively walks back through common address wrappers. Declare operations terminate the recursion by returning their `uniq_name`. Designate and coordinate operations append record component names when they can statically identify them. Unknown or unsupported producer operations return an empty string.

## Dependencies

The file includes FIR builder support, MIF ops, kind mapping support, HLFIR ops, MLIR func ops, and LLVM `TypeSwitch`. Its actual implementation depends most strongly on FIR/HLFIR op classes and `fir::RecordType` field metadata.

## Integration points

This helper integrates MIF lowering with FIR/HLFIR declaration naming. It bridges high-level designations and low-level address operations so later MIF consumers can still identify entities after boxing, reboxing, emboxing, loading, or coordinate selection.

## Risks

The function returns an empty string silently for unrecognized producer patterns, which can hide missing name propagation until a later consumer needs the name. Component reconstruction is best-effort and depends on integer field indices matching `RecordType` field order. The `mlir::Value` case inside the coordinate index switch currently calls `getFullUniqName(v)` but does not append its result, so dynamic indices do not enrich the returned name.

## Test/build signals

Good tests should cover declared variables, HLFIR designates, FIR declares, nested component paths, boxed/reboxed values, and unsupported values. Build signals are C++ compilation against changing FIR/HLFIR op APIs and MLIR verification for code paths that depend on recovered MIF names.
