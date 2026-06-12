# Research: sources/llvm-project/lldb/source/Plugins/Language/ObjC/Cocoa.cpp

## Purpose
This file implements general Cocoa and Objective-C summary providers for LLDB. It formats common Foundation objects and ObjC runtime values such as `NSBundle`, `NSTimeZone`, `NSNotification`, `NSMachPort`, `NSIndexSet`, `NSNumber`, `NSDecimalNumber`, `NSURL`, `NSDate`, ObjC `Class`, `NSData`, `BOOL`, CF booleans, and selectors.

## Important APIs/data structures
The exported providers include `NSBundleSummaryProvider`, `NSTimeZoneSummaryProvider`, `NSNotificationSummaryProvider`, `NSMachPortSummaryProvider`, `NSIndexSetSummaryProvider`, `NSNumberSummaryProvider`, `NSDecimalNumberSummaryProvider`, `NSURLSummaryProvider`, `NSDateSummaryProvider`, `ObjCClassSummaryProvider`, `ObjCClassSyntheticFrontEndCreator`, `NSDataSummaryProvider<needs_at>`, `ObjCBOOLSummaryProvider`, `ObjCBooleanSummaryProvider`, `ObjCSELSummaryProvider<is_sel_ptr>`, and `GetOSXEpoch`. Helper structures `DoubleBits` and `TaggedDoubleBits` decode tagged `NSDate` payloads.

## Control flow
Most summary providers first obtain the process, ObjC runtime, class descriptor, pointer size, object address, and class name. They then select known Foundation private layouts by class name and read fields at pointer-size-based offsets. `NSNumberSummaryProvider` has the richest dispatch: it handles CF booleans, decimal numbers, constant integer/float/double classes, tagged pointer numeric encodings, older and newer `__NSCFNumber` formats, and 128-bit integer payloads. `NSURLSummaryProvider` recursively formats base URLs and combines summaries. `NSDateSummaryProvider` handles normal, calendar, constant, and tagged date encodings before converting Cocoa epoch seconds to UTC. Template instantiations at the end materialize `NSDataSummaryProvider` and `ObjCSELSummaryProvider` variants.

## Dependencies
The implementation depends on `Cocoa.h`, `NSString.h`, `ObjCConstants.h`, Apple ObjC runtime descriptors, Clang type system helpers, LLDB value objects, process memory reads, language-specific formatter prefix/suffix support, `StringPrinter`, `Mangled`, `Host/Time`, LLVM `APInt`, `bit_cast`, and error utilities.

## Integration points
`Cocoa.h` declares these callbacks for ObjC formatter registration. Collection-specific files use shared declarations for `NSArray`, `NSIndexPath`, `NSError`, and `NSException` creators. String, URL, notification, bundle, timezone, exception, and error summaries reuse `NSStringSummaryProvider`. `GetOSXEpoch` is shared with CoreFoundation absolute time formatting.

## Risks
This file is highly dependent on private Foundation layouts and Foundation version thresholds. Pointer-size offsets, tagged pointer encodings, and class names can change between OS releases. Several providers return false on missing runtime descriptors or failed memory reads, so degraded debug info or remote target restrictions can disable summaries. Numeric formatting has unsupported preserved-number cases. Date conversion assumes POSIX time behavior and has special-cased distant-past handling.

## Test/build signals
Tests should exercise each supported class name, tagged and non-tagged `NSNumber`/`NSDate`, old and new Foundation versions, nil or invalid pointers, selector pointer and value modes, and language prefix/suffix behavior. Build signal is successful ObjC plugin compilation; runtime signal is stable LLDB summaries for representative Foundation objects across Apple OS versions.
