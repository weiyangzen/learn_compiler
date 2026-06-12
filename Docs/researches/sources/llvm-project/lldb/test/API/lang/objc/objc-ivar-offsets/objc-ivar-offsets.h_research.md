# Research: sources/llvm-project/lldb/test/API/lang/objc/objc-ivar-offsets/objc-ivar-offsets.h

## Purpose
- Source fixture for `sources/llvm-project/lldb/test/API/lang/objc/objc-ivar-offsets` written as Objective-C/header.
- Declares Objective-C interface(s): `BaseClass : NSObject, DerivedClass : BaseClass`.

## Important APIs and Data Structures
- Objective-C interfaces/categories: `BaseClass : NSObject, DerivedClass : BaseClass`.
- Properties include: `@property int backed_int;; @property int unbacked_int;; @property int derived_backed_int;; @property int derived_unbacked_int;`.
- Representative ivar/field declarations: `int _backed_int; int _unbacked_int; int backed_int; int unbacked_int; int _derived_backed_int; int _derived_unbacked_int; int derived_backed_int; int derived_unbacked_int`.

## Control Flow
- No executable control flow beyond declarations.

## Dependencies
- Includes/imports: `<objc/NSObject.h>, <stdint.h>`.
- Uses Foundation/Objective-C runtime types such as `NSObject`, `NSString`, `NSNumber`, or related classes where present.

## Integration Points
- Built by the companion Makefile/test in `sources/llvm-project/lldb/test/API/lang/objc/objc-ivar-offsets` and exercised by LLDB API or inline tests.

## Risks
- Foundation and Objective-C runtime formatting can vary by OS/runtime version.

## Test and Build Signals
- File has 28 line(s); validate by running the companion LLDB API test for `sources/llvm-project/lldb/test/API/lang/objc/objc-ivar-offsets`.
