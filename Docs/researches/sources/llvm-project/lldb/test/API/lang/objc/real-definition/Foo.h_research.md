# Research: sources/llvm-project/lldb/test/API/lang/objc/real-definition/Foo.h

## Purpose
- Source fixture for `sources/llvm-project/lldb/test/API/lang/objc/real-definition` written as Objective-C/header.
- Declares Objective-C interface(s): `Foo : NSObject`.

## Important APIs and Data Structures
- Objective-C interfaces/categories: `Foo : NSObject`.
- Representative ivar/field declarations: `Bar *_bar`.

## Control Flow
- No executable control flow beyond declarations.

## Dependencies
- Includes/imports: `<Foundation/Foundation.h>, "Bar.h"`.
- Uses Foundation/Objective-C runtime types such as `NSObject`, `NSString`, `NSNumber`, or related classes where present.

## Integration Points
- Built by the companion Makefile/test in `sources/llvm-project/lldb/test/API/lang/objc/real-definition` and exercised by LLDB API or inline tests.

## Risks
- Foundation and Objective-C runtime formatting can vary by OS/runtime version.

## Test and Build Signals
- File has 11 line(s); validate by running the companion LLDB API test for `sources/llvm-project/lldb/test/API/lang/objc/real-definition`.
