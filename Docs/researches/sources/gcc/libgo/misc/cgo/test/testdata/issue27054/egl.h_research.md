# Research: sources/gcc/libgo/misc/cgo/test/testdata/issue27054/egl.h

## Purpose
This is a minimal EGL header fragment for a cgo parser regression. It models just enough of `EGL/egl.h` to test opaque graphics-handle typedefs.

## Important APIs/Data Structures
The defined types are `EGLDisplay` and `EGLConfig`, both represented as `void *`.

## Control Flow
There is no control flow; the file only contributes typedefs.

## Dependencies
It depends only on the test harness and C parser, not on a real EGL installation.

## Integration Points
It integrates with issue 27054 coverage around cgo’s handling of opaque graphics API types.

## Risks
The main risk is parser drift that changes how pointer typedefs are exposed to Go, which would only show up when real-world graphics bindings are generated.

## Test/Build Signals
The natural validation path is the cgo test that compiles this fixture and checks the cross-language behavior it encodes.
