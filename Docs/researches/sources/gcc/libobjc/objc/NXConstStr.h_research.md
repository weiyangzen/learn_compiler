# Research: sources/gcc/libobjc/objc/NXConstStr.h

## Purpose
`objc/NXConstStr.h` declares the minimal `NXConstantString` Objective-C class interface shipped with the GNU runtime. It gives compiler-emitted constant-string objects a class surface with query methods for the C string and its length.

## Important APIs/Data Structures
The interface declares ivars `char *c_string` and `unsigned int len`, plus methods `- (const char *)cString` and `- (unsigned int)length`. The class inherits from `Object`, so it depends on the runtime's minimal root-class interface.

## Control Flow
The header contains no executable logic. Its implicit object model is that constant-string instances expose stored string bytes and length through the two declared methods.

## Dependencies
It depends on `Object.h` and the Objective-C compiler. The actual method implementations and object creation path are outside this header, but the ivar layout must remain compatible with the runtime's constant-string instances.

## Integration Points
`init.c` mentions static-instance fixup for constant strings, and `module-abi-8.h` defines the low-level object/class layouts those instances inhabit. This header is the public-facing type declaration that lets Objective-C code interact with those runtime-managed constant strings.

## Risks
Because this is a minimal runtime class rather than a Foundation string type, callers expecting richer NSString-like semantics will not find them here. Any mismatch between compiler-emitted constant-string layout and these ivar declarations would also break method implementations or static-instance fixup.

## Test/Build Signals
Build success means Objective-C sources can include the header and compile references to `NXConstantString`. Runtime health is that constant strings loaded through the runtime return stable `cString` and `length` answers after static instance initialization.
