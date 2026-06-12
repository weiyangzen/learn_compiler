# Research: sources/gcc/libobjc/encoding.c

## Purpose
`encoding.c` implements the GNU Objective-C runtime's type-encoding parser and layout engine. It answers size, alignment, argument-decoding, qualifier, and structure-layout questions from encoded type strings, which are needed by reflection APIs and by GC layout generation in the listed runtime sources.

## Important APIs/Data Structures
Major exported routines include `objc_sizeof_type`, `objc_alignof_type`, `objc_aligned_size`, `objc_promoted_size`, `objc_skip_type_qualifiers`, `objc_skip_typespec`, `objc_skip_offset`, `objc_skip_argspec`, `method_copyReturnType`, `method_copyArgumentType`, `method_getReturnType`, `method_getArgumentType`, `method_getNumberOfArguments`, `objc_get_type_qualifiers`, `objc_layout_structure`, `objc_layout_structure_next_member`, `objc_layout_finish_structure`, and `objc_layout_structure_get_info`. The core state carrier is `struct objc_struct_layout`, which is advanced incrementally while parsing struct or union members.

## Control Flow
Most entry points start by skipping quoted ivar names and type qualifiers, then dispatch on the first encoding byte. Primitive encodings return direct `sizeof`/`__alignof__` answers, while arrays, vectors, structs, unions, bitfields, pointers, and complex numbers recurse into helper logic. Method-type helpers walk the concatenated return/argument encoding string by repeatedly calling `objc_skip_argspec`, and structure-layout helpers maintain bit-size and alignment state across members until `objc_layout_finish_structure` rounds the record to its final ABI alignment.

## Dependencies
The file depends on `objc/runtime.h`, `objc-private/module-abi-8.h` for `struct objc_method`, and `objc-private/error.h` for hard aborts on malformed encodings. It also pulls in GCC target headers (`tconfig.h`, `coretypes.h`, `tm.h`) and uses target alignment macros, which is why it contains compatibility shims for PowerPC/Darwin-specific alignment logic.

## Integration Points
`gc.c` consumes the exported layout helpers to build GC pointer bitmaps from ivar type encodings. Reflection-oriented APIs in the runtime and any caller inspecting `method->method_types` or `ivar->ivar_type` rely on this file to interpret the ABI-8 strings consistently with the compiler.

## Risks
This file intentionally aborts on unknown or malformed encodings, so corrupted metadata can terminate the process rather than surfacing as recoverable runtime errors. The target-specific alignment emulation is also brittle: it reaches into GCC backend macros and carries Darwin/PowerPC special cases, which means compiler-side ABI drift can desynchronize the runtime's computed layout from the compiler's actual object layout.

## Test/Build Signals
Build success requires the GCC backend headers and alignment macros used here to remain compatible with standalone runtime compilation. Runtime confidence comes from consistent answers across the API family: sizes, alignments, argument counts, and `objc_layout_*` output must agree with compiler-emitted metadata, or downstream consumers such as GC descriptor generation will misbehave.
