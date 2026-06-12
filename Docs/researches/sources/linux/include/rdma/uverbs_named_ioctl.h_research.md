# Research: sources/linux/include/rdma/uverbs_named_ioctl.h

## Purpose
`uverbs_named_ioctl.h` provides naming macros that let uverbs object and method definitions be generated with module-specific symbol names derived from `UVERBS_MODULE_NAME`.

## Important APIs/Data Structures
The file defines symbol construction helpers `UVERBS_METHOD(id)`, `UVERBS_HANDLER(id)`, and `UVERBS_OBJECT(id)`, plus local static array-name helpers for method attributes and object methods. It exposes declaration macros for named methods, destroy methods, named objects, global methods, driver method trees, and simple driver attribute extensions.

Important macros are `DECLARE_UVERBS_NAMED_METHOD`, `DECLARE_UVERBS_NAMED_METHOD_DESTROY`, `DECLARE_UVERBS_NAMED_OBJECT`, `DECLARE_UVERBS_GLOBAL_METHODS`, `ADD_UVERBS_METHODS`, and `ADD_UVERBS_ATTRIBUTES_SIMPLE`.

## Control Flow
A source file defines `UVERBS_MODULE_NAME`, includes this header, then uses the macros to create static `uverbs_method_def` and `uverbs_object_def` instances. The generated definitions reference handlers named through `UVERBS_HANDLER(method_id)` or the default destroy handler.

## Dependencies
This header requires `rdma/uverbs_ioctl.h` and refuses to compile unless `UVERBS_MODULE_NAME` is defined before inclusion. It relies on the base `uverbs_method_def`, `uverbs_attr_def`, and `uverbs_object_def` structures.

## Integration Points
RDMA core and driver uverbs files use these macros to keep object/method symbol names unique per module while still using common method IDs. The generated objects are later chained into uapi definitions or driver extension tables.

## Risks
The largest risks are macro naming collisions and missing/incorrect handler names. Because several arrays are static and generated from IDs, repeated method IDs in the same translation unit can collide. Forgetting `UVERBS_MODULE_NAME` intentionally breaks the build.

## Test/Build Signals
Build signals are strong: missing module name, missing handler symbols, duplicate static symbols, or bad attribute/object pointers fail compilation or linking. Runtime behavior is validated indirectly by uverbs parser tests that confirm generated object and method tables expose the intended attributes.
