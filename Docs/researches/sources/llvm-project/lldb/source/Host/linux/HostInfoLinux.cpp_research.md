# Research: sources/llvm-project/lldb/source/Host/linux/HostInfoLinux.cpp

## Purpose
Provides Linux host metadata: distribution ID, current executable path, and 32/64-bit host architecture support.

## Important APIs/Data Structures
- `HostInfoLinuxFields` caches the distribution ID string.
- `Initialize`/`Terminate` manage the static fields allocation.
- `GetDistributionId()` reads release metadata.
- `GetProgramFileSpec()` resolves `/proc/self/exe`.
- `ComputeHostArchitectureSupport()` fills 32-bit and 64-bit `ArchSpec` values.

## Control Flow
Initialization allocates global storage after the POSIX base initializes. Distribution detection reads common os-release style files through `FileSystem` and normalizes an ID. Program path reads the procfs self executable symlink. Architecture support starts from LLVM host information and adjusts compatible 32-bit variants when the host can execute them.

## Dependencies
Depends on `HostInfoLinux.h`, LLDB `FileSystem`, logging, `llvm::Threading`, `sys/utsname`, `unistd`, and mutex/optional support.

## Integration Points
Used by LLDB's host platform initialization, diagnostics, support-path lookup, architecture defaults, and Linux platform plugin behavior.

## Risks
Distribution detection depends on filesystem conventions and can return empty/unknown on minimal systems. `/proc/self/exe` can fail in constrained containers. Architecture compatibility assumptions must track kernel and toolchain support.

## Test/Build Signals
Linux host tests should validate init/terminate lifetime, distro parsing from release files, executable resolution, and architecture support on 32-bit, 64-bit, and containerized environments.
