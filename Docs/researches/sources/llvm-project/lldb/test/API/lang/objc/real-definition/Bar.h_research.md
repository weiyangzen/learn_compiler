# Research: sources/llvm-project/lldb/test/API/lang/objc/real-definition/Bar.h

## Purpose
- Source fixture for `sources/llvm-project/lldb/test/API/lang/objc/real-definition` written as Objective-C/header.
- Declares Objective-C interface(s): `Bar : NSObject`.

## Important APIs and Data Structures
- Objective-C interfaces/categories: `Bar : NSObject`.
- Representative ivar/field declarations: `class InternalClass; InternalClass *storage`.

## Control Flow
- No executable control flow beyond declarations.

## Dependencies
- Includes/imports: `<Foundation/Foundation.h>`.
- Uses Foundation/Objective-C runtime types such as `NSObject`, `NSString`, `NSNumber`, or related classes where present.

## Integration Points
- Built by the companion Makefile/test in `sources/llvm-project/lldb/test/API/lang/objc/real-definition` and exercised by LLDB API or inline tests.

## Risks
- Foundation and Objective-C runtime formatting can vary by OS/runtime version.

## Test and Build Signals
- File has 12 line(s); validate by running the companion LLDB API test for `sources/llvm-project/lldb/test/API/lang/objc/real-definition`.
