# Research: sources/gcc/libobjc/objc/runtime.h

## Purpose
This header defines the modern GNU Objective-C runtime public API. It is the contract layer between Objective-C user code, the libobjc implementation, and compiler-generated runtime calls. The file centralizes the object, class, method, protocol, memory, and type-encoding interfaces, while also documenting compatibility differences versus the Apple/NeXT runtime.

## Important APIs/Data Structures
- `Ivar`, `Property`/`objc_property_t`, `Method`, and `Category` are opaque handle types used by the public API.
- `struct objc_method_description` exposes a selector plus its type encoding for protocol/method introspection.
- Type-encoding constants such as `_C_ID`, `_C_INT`, `_C_STRUCT_B`, and qualifier flags such as `_F_CONST`, `_F_BYREF`, `_F_GCINVISIBLE` define the encoding grammar consumed by the runtime.
- Inline `object_getClass(id)` is the only implementation in the header; it returns `object->class_pointer` or `Nil`.
- Major API families are declared for:
  - selectors: `sel_getName`, `sel_registerName`, `sel_registerTypedName`, `sel_copyTypedSelectorList`, `sel_getTypedSelector`
  - object lifecycle: `class_createInstance`, `object_copy`, `object_dispose`, `object_setClass`
  - ivars/properties: `class_getInstanceVariable`, `object_getIvar`, `class_addIvar`, `class_getProperty`
  - class metadata and mutation: `objc_getClass`, `class_getSuperclass`, `class_addMethod`, `class_replaceMethod`
  - methods/protocols: `class_getMethodImplementation`, `class_copyMethodList`, `protocol_copyMethodDescriptionList`
  - memory/GC helpers: `objc_malloc`, `objc_calloc`, `class_ivar_set_gcinvisible`
  - encoding helpers: `objc_sizeof_type`, `objc_skip_typespec`, `objc_layout_structure`
- `struct objc_struct_layout` supports structure layout walking used by encoding helpers.
- `_objc_load_callback` and fast enumeration support (`objc_enumerationMutation`, `objc_setEnumerationMutationHandler`, `struct __objcFastEnumerationState`) expose integration points for loader and collection libraries.

## Control Flow
- The header itself has almost no runtime control flow; it declares API surfaces and ties each family to the implementation file that owns behavior.
- The one inline path is `object_getClass`: nil-check, then direct class pointer return.
- Extensive comments define expected control flow in implementation files:
  - method lookup may trigger `+resolveClassMethod:` / `+resolveInstanceMethod:` and then forwarding
  - class construction follows allocate -> mutate -> register
  - protocol/property APIs may return empty results when the traditional ABI lacks backing metadata
  - enumeration mutation calls a handler and then aborts

## Dependencies
- Includes `objc.h` for core runtime types like `id`, `Class`, `SEL`, and `Protocol`.
- Includes `objc-decls.h` for `objc_EXPORT` and C/C++ linkage annotations.
- The declarations are split across implementation units mentioned in comments: `selector.c`, `objects.c`, `ivars.c`, `class.c`, `sendmsg.c`, `methods.c`, `protocols.c`, `memory.c`, `gc.c`, `encoding.c`, `objc-foreach.c`, and `init.c`.

## Integration Points
- Compiler-generated Objective-C code depends on the type encodings and object/class APIs declared here.
- Runtime implementations in libobjc must preserve the ABI implied by these declarations, especially exported inline-sensitive functions such as `class_getMethodImplementation` and the selector APIs.
- Foundation-like libraries integrate through protocol introspection, enumeration mutation handling, unknown-class handlers, and forwarding-related APIs.
- The documented Apple compatibility notes indicate where portability layers must branch for GNU runtime specifics.

## Risks
- This header exposes a very large ABI surface; changing signatures, typedefs, or semantics would break compiler output and external libraries.
- Several comments explicitly document incomplete or traditional-ABI-limited behavior, especially properties, optional protocol members, GC layout, associated objects, and some compatibility APIs.
- Some APIs are documented as not thread-safe, notably `object_setClass`, unknown-class handler installation, and enumeration mutation handler installation.
- The type-encoding helpers are documented as fragile for complex structures, which makes them risky integration points for forwarding or reflection-heavy code.

## Test/Build Signals
- The header guard `__objc_runtime_INCLUDE_GNU` and `extern "C"` support show it is intended for broad inclusion in C and C++ builds.
- Per-section comments map declarations to owning implementation files, giving a concrete build signal for where link failures should be resolved.
- Compatibility notes and TODOs are strong maintenance signals: tests should cover GNU-specific selector typing, method resolution/forwarding, class construction, protocol copying, and type-layout parsing behavior.
