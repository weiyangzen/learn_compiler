# Research: sources/llvm-project/lldb/include/lldb/Host/windows/ProcessLauncherWindows.h

## Purpose
Declares the Windows process launcher and helper objects for extended startup attributes.

## Important APIs and Data Structures
`ProcThreadAttributeList` owns a `PROC_THREAD_ATTRIBUTE_LIST`, creates it for `STARTUPINFOEXW`, installs pseudo-console attributes, and frees it in the destructor. `ProcessLauncherWindows` overrides `LaunchProcess`, computes inherited handles, opens stdio redirection handles, and exposes command-line flattening helpers returning wide strings.

## Control Flow
Launch code converts `ProcessLaunchInfo` into Windows startup structures, prepares stdio and inherited handle lists, optionally attaches a ConPTY, flattens arguments into a Windows command line, calls process creation, and returns a `HostProcess` or `Status` error.

## Dependencies
Depends on process launch info, process launcher base, Windows startup/handle APIs, LLVM `ErrorOr`, Windows errors, `ScopeExit`, and string utilities.

## Integration Points
Integrates LLDB's cross-platform launch model with Windows `CreateProcessW`, handle inheritance, pseudo console support, and file action handling.

## Risks
Windows command-line quoting, handle inheritance, ConPTY attribute lifetime, and stdio redirection are high-risk. A leaked inheritable handle can keep pipes alive or expose resources to the child.

## Test/Build Signals
Signals include Windows launch API tests, argument quoting tests, stdio redirection tests, ConPTY process tests, and Windows host builds.
