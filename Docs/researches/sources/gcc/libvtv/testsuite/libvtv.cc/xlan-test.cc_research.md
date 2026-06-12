# Research: sources/gcc/libvtv/testsuite/libvtv.cc/xlan-test.cc

## Purpose
This testcase models a Xerces-like hierarchy that mixes custom allocation, multiple inheritance, and an abstract grammar interface. It checks that VTV accepts repeated virtual calls through a `Grammar&` that is rebound to different most-derived objects.

## Important APIs/Data Structures
- Important types are `XMemory`, `XSerializable`, `Grammar`, `SchemaGrammar`, and `OtherGrammar`.
- Key virtual APIs are `isSerializable`, `serialize`, `getGrammarType`, and `getValidated`.

## Control Flow
`main` creates one `SchemaGrammar` and one `OtherGrammar`, binds a `Grammar&` to them in turn, and in each iteration calls virtual methods through the base reference to decide which diagnostic string to print.
The file also defines custom `operator new/delete` in `XMemory`, although the stack-allocated objects in `main` mean that allocator path is not the dominant runtime behavior here.

## Dependencies
It depends on `printf`, multiple inheritance, pure virtual interfaces, and compiler-generated VTV checks.

## Integration Points
The testcase approximates a real application object model where one logical interface is shared by unrelated concrete grammar classes.

## Risks
- The assignment `sGrammar = oPtr` uses object assignment through a reference, which copies base-subobject state rather than rebinding the reference; the test is intentionally quirky and should be read as a dispatch regression, not as exemplary application code.

## Test/Build Signals
The file carries `// { dg-do run }`, so the primary signal is successful compile and execution inside the `libvtv` testsuite with virtual-table verification instrumentation enabled.
