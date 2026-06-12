# Research: sources/llvm-project/lldb/source/Plugins/ABI/Mips/ABISysV_mips64.cpp

## Purpose
Implements LLDB's 64-bit MIPS System V ABI plugin. It provides register metadata, plugin creation, expression-call setup, return-value handling for scalar, floating, vector, and small aggregate cases, unwind plans, and callee-save classification for MIPS64 targets.

## Important APIs/data structures
- `LLDB_PLUGIN_DEFINE(ABISysV_mips64)` defines the plugin entry.
- `g_register_infos_mips64` is the 64-bit register table; generic argument mappings cover `r4` through `r11`.
- `CreateInstance` accepts architectures matching `arch.GetTriple().isMIPS64()`.
- `PrepareTrivialCall` supports up to eight register arguments.
- `GetReturnValueObjectImpl` contains the substantive result-classification logic for integer, pointer, floating-point, vector, and aggregate returns.
- `RegisterIsCalleeSaved` classifies preserved registers using the register byte offset divided by 8.

## Control flow
Initialization registers `sysv-mips64`; termination unregisters it. `PrepareTrivialCall` writes up to eight arguments into generic arg registers, 16-byte-aligns `sp`, clears `zero`, writes `sp`, `ra`, `pc`, and writes `r25` with the function address for PIC calls. Calls with more than eight arguments are rejected.

`SetReturnValueObject` writes integer and pointer returns up to 128 bits into `r2`/`r3`, rejects vector returns, and leaves floating-point setting as a TODO. `GetReturnValueObjectImpl` reads scalar integer/pointer values from `r2`, soft-float values from `r2`/`r3`, hard-float values from `f0` and sometimes `f2`, small structures up to 16 bytes from FP or GP return registers depending on fields, vectors up to 16 bytes from `r2`/`r3`, and larger aggregate/vector values through the address held in `r2`.

Unwind plans use CFA `r29 + 0` and previous PC in `r31`; default unwind marks unspecified registers undefined.

## Dependencies
Uses LLDB plugin, process, target, register, value-object, data extraction, logging, and unwind APIs. LLVM `Triple` gates architecture selection and `STLExtras` provides array sizing. `ArchSpec` MIPS FP flags drive soft-vs-hard-float return extraction.

## Integration points
The plugin is built into `lldbPluginABIMips`, registered with `PluginManager`, and consumed through `RegInfoBasedABI`. It interfaces with process register contexts by generic LLDB register numbers and by concrete names such as `r2`, `r3`, `r25`, `f0`, `f1`, and `f2`.

## Risks
Stack argument passing for more than eight arguments is not supported. Floating-point return setting is explicitly unimplemented. Small-aggregate return reconstruction depends on field layout inspection and byte-order-sensitive register copying. Callee-save detection assumes register table offsets map directly to register numbers. Reinterpret casts for floating values depend on local representation details.

## Test/build signals
Build signal is successful compilation in `lldbPluginABIMips`. Runtime coverage should include eight-argument call setup, rejection of ninth argument, PIC `r25` setup, integer/pointer returns up to 128 bits, soft/hard float returns including long double, FP-only and mixed small structs, large aggregate memory returns, and MIPS64 unwind behavior.
