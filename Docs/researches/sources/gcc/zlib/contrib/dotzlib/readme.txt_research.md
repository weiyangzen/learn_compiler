# Research: sources/gcc/zlib/contrib/dotzlib/readme.txt

## Purpose
This readme documents the DotZLib .NET wrapper library, its directory layout, test arrangement, and supported build paths.

## Important APIs/Data Structures
- Describes wrapper coverage: inflate/deflate memory buffers, .NET gzip-style streaming wrappers, and checksum wrappers.
- Points to `DotZLib/UnitTests.cs` as usage examples and tests.
- Lists build artifacts: `DotZLib.build`, `DotZLib.sln`, `DotZLib.dll`, and `DotZLib.chm`.
- Build toggles: NAnt properties `debug` and `nunit`.

## Control Flow
The document starts with a high-level description of the wrapper's functionality and repository layout, then explains how unit tests are conditionally included. It finishes with two build workflows: Visual Studio .NET 2003 and NAnt, including output locations and example commands.

## Dependencies
- Requires `ZLib1.dll` as the native library the wrapper targets.
- Depends on .NET/Visual Studio 2003 or NAnt environments.
- Uses NUnit 2.1+ when tests are enabled.

## Integration Points
- Bridges managed .NET code to the native zlib DLL.
- Exposes examples and tests through `UnitTests.cs`.
- Integrates with Microsoft and NAnt build tooling instead of GCC build logic.

## Risks
- The toolchain assumptions are old enough that modern .NET environments may need compatibility work.
- The wrapper depends on a particular native DLL naming convention (`ZLib1.dll`), which can complicate deployment.
- Optional test inclusion via build defines means test coverage can be omitted accidentally in release builds.

## Test/Build Signals
- Successful `DotZLib.dll` generation under VS.Net or NAnt is the main build signal.
- Enabling `nunit` and compiling `UnitTests.cs` provides the explicit test signal.
- The readme’s example NAnt commands document the expected build matrix.
