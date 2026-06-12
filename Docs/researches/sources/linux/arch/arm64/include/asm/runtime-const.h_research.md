# Research: sources/linux/arch/arm64/include/asm/runtime-const.h

## Purpose
This header implements arm64 runtime-constant patching for the core kernel: it emits placeholder instructions and records fixup locations so boot code can patch immediate fields to architecture-dependent values after load.

## Important APIs/data structures
The main interfaces are the code-generation macros `runtime_const_ptr(sym)`, `runtime_const_shift_right_32(val, sym)`, and `runtime_const_init(type, sym)`, plus the patch helpers `__runtime_fixup_16()`, `__runtime_fixup_caches()`, `__runtime_fixup_ptr()`, `__runtime_fixup_shift()`, and `runtime_const_fixup()`.

## Control flow
The runtime path is two-stage. First, use-site macros emit placeholder instructions and place relative references into custom ELF sections named after the target symbol. Later, `runtime_const_init(type, sym)` locates the section bounds and calls `runtime_const_fixup()` to iterate through recorded relocation slots. Each slot is patched by a type-specific function that rewrites immediate fields in the instruction stream via a writable alias (`lm_alias(where)`) and then cleans/invalidate caches over the modified instruction sequence.

## Dependencies
It depends on `asm/cacheflush.h` for cache maintenance, `asm/byteorder.h` for endianness-aware instruction patching, and the kernel text-mapping alias helpers used by `lm_alias()`. It explicitly rejects `MODULE` builds because this mechanism is only intended for built-in kernel code.

## Integration points
Low-level arm64 code that wants a boot-time-patched constant rather than a normal relocation uses these macros. The mechanism is adjacent to the broader arm64 text-patching infrastructure but specialized for simple pointer/immediate fixups.

## Risks
Instruction encoding details are baked into the fixup helpers. If the emitted instruction sequence changes, the fixup code must change with it. Cache maintenance is mandatory after patching executable text. The `#error` for modules is important because module loading and relocation rules differ from the built-in kernel assumptions here.

## Test/build signals
Compile-time signals include the hard failure for `MODULE`. Runtime validation comes from successful boot-time patching and correct execution of the patched instructions. Bugs would usually appear as bad constants in early boot or crashes in patched code paths.
