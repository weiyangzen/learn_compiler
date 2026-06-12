# Research: sources/gcc/libgo/misc/cgo/test/testdata/issue26213/jni.h

## Purpose
This is a reduced JNI header fragment used to test cgo’s treatment of Java object typedefs without depending on a full JVM SDK.

## Important APIs/Data Structures
The file defines `jobject` as `void*` and then aliases many Java object handle types such as `jclass`, `jstring`, `jarray`, `jobjectArray`, and `jweak` to it.

## Control Flow
There is no executable control flow; the file is purely a type-definition fixture.

## Dependencies
It depends only on the C parser. The comments explicitly say it simulates the relevant Android NDK/JNI surface in minimal form.

## Integration Points
It integrates with issue 26213, where cgo had to correctly represent opaque pointer-like typedef families coming from JNI headers.

## Risks
Even though the header is tiny, cgo must preserve the distinction between aliases and non-pointer types like `jvalue` mentioned in the comment. Oversimplifying all typedefs could break real-world JNI bindings.

## Test/Build Signals
The natural validation path is the cgo test that compiles this fixture and checks the cross-language behavior it encodes.
