# Research: sources/gcc/libobjc/exception.c

## Purpose
`exception.c` implements GNU Objective-C native exception support on top of the system unwinder. It defines the personality function, exception object wrapper, matcher and uncaught-handler hooks, and the public throw entry point used by compiler-generated `@throw` code.

## Important APIs/Data Structures
Public hooks are `objc_setExceptionMatcher`, `objc_setUncaughtExceptionHandler`, and `objc_exception_throw`. Internal state includes the default matcher `is_kind_of_exception_matcher`, the exception class tag `GNUCOBJC`, `struct ObjcException` (unwind header plus Objective-C object payload and cached landing-pad data), and `struct lsda_header_info` used to parse language-specific data tables.

## Control Flow
The personality routine parses LSDA metadata for the current frame, walks the call-site and action tables, and decides whether the frame contributes a cleanup or a matching handler. On search phase it caches landing-pad information for domestic exceptions; on cleanup/handler phase it installs the handler context and returns control to the landing pad. `objc_exception_throw` allocates and initializes `struct ObjcException`, raises it through the unwinder, and if no handler is found invokes the optional uncaught-exception handler before aborting.

## Dependencies
The file depends on `objc/runtime.h`, `objc/objc-exception.h`, the system unwind interfaces (`unwind.h`, `unwind-pe.h`), and class hierarchy traversal through `class_getSuperclass`. It also contains conditional logic for ARM EABI, SJLJ exceptions, and SEH, so compiler/unwinder ABI details are a direct dependency.

## Integration Points
Compiler-generated Objective-C EH code links against the personality symbol selected here and routes `@throw` through `objc_exception_throw`. Runtime class metadata is consulted by the default matcher, and higher-level libraries can replace matcher and uncaught-handler hooks through the public header.

## Risks
This code sits on an ABI boundary with the system unwinder, so target-specific unwinding differences are the main risk. Foreign exceptions receive limited handling, exception specifications are treated as unsupported, and any mismatch between emitted LSDA format and the parser here can produce missed handlers, aborts, or broken rethrow behavior.

## Test/Build Signals
Build success requires a compatible unwinder and correct target personality symbol selection. Runtime signals are behavioral: matching `@catch` clauses must receive subclass instances, cleanups must run during forced unwinds, and uncaught exceptions must end in the installed handler or process abort rather than silent corruption.
