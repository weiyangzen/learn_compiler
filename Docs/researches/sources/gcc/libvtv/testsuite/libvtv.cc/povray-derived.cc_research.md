# Research: sources/gcc/libvtv/testsuite/libvtv.cc/povray-derived.cc

## Purpose
This testcase is a reduced case from POV-Ray. It exercises a nested template derived from a private abstract handler, then calls the virtual method through a stored base pointer inside a node structure.

## Important APIs/Data Structures
- Important types are `POVMS_MessageReceiver::Handler`, nested template `MemberHandler<T>`, and `HandlerNode`.
- Key operations are allocating `new MemberHandler<int>(xx)` and later calling `receiver->handler->print()`.

## Control Flow
`foo` allocates a `HandlerNode` and stores a `MemberHandler<int>` behind the abstract `Handler*`. `try_call` then performs a virtual `print()` through the erased base pointer. `main` just wires those two calls together.

## Dependencies
It depends on `printf`, templates, nested classes, and compiler-generated VTV checks on the virtual `print` dispatch.

## Integration Points
The testcase checks that VTV copes with private nested abstract bases and template-derived handlers similar to callback systems in real applications.

## Risks
- Ownership is intentionally incomplete: allocated handlers/nodes are never freed because the focus is dispatch verification rather than cleanup.

## Test/Build Signals
The file carries `// { dg-do run }`, so the primary signal is successful compile and execution inside the `libvtv` testsuite with virtual-table verification instrumentation enabled.
