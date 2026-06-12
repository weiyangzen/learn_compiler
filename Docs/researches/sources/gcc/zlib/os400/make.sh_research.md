# Research: sources/gcc/zlib/os400/make.sh

## Purpose
This shell script is the full OS/400 build and installation driver for zlib. Because `make` is not assumed to exist on OS/400, the script handles object creation, header installation, service-program creation, binding-directory setup, documentation copying, and versioned backup generation directly through shell logic plus `system` invocations of native OS/400 commands.

## Important APIs/Data Structures
Key configuration variables are `TARGETLIB`, `STATBNDDIR`, `DYNBNDDIR`, `SRVPGM`, `IFSDIR`, `TGTCCSID`, `DEBUG`, `OPTIMIZE`, `OUTPUT`, and `TGTRLS`. Important helper procedures are `action_needed()`, `make_module()`, `db2_name()`, and `copy_hfile()`. External artifacts include DB2 source files, IFS include symlinks, compiled `*.MODULE` objects, a service program, and binding directories.

## Control Flow
The script normalizes its own path, discovers `TOPDIR`, extracts the zlib version from `treebuild.xml`, then incrementally creates the target library and source files if missing. It copies documentation and headers into DB2 source members, creates IFS symlinks for headers, installs the RPG include member `zlib.inc`, synthesizes `os400.c` with version/date metadata, compiles it, then enumerates source files from `treebuild.xml` and compiles each one via `make_module()`. If anything changed, it rebuilds the static binding directory, copies export binding source `bndsrc`, creates the service program, snapshots a versioned backup object, and refreshes the dynamic binding directory.

## Dependencies
This script depends on the OS/400 `system` command, native CL commands such as `CRTLIB`, `CRTSRCPF`, `CPY`, `CRTCMOD`, `CRTBNDDIR`, `ADDBNDDIRE`, `CRTSRVPGM`, and `CRTDUPOBJ`, plus shell tools like `sed`, `basename`, `tr`, `ln`, and `mkdir`. It also relies heavily on `treebuild.xml` to define the source list and header dependencies.

## Integration Points
The script is the main integration point between portable zlib sources and the OS/400 object model. It bridges IFS file names to DB2 object names, adjusts headers for RPG/C interoperability with `#pragma enum(int)`, exposes both static and dynamic binding directories for consumers, and installs the RPG-friendly include alongside the C headers.

## Risks
The build logic is tightly coupled to OS/400 object naming limits and to the exact structure of `treebuild.xml`; drift in either can cause stale rebuilds or missing dependencies. `action_needed()` and the XML-parsing dependency scan are timestamp-driven and shell-constructed, so quoting or format changes can silently break incremental behavior. The script also assumes a working symlink model under `IFSDIR`, which may not match all deployment constraints.

## Test/Build Signals
Successful execution produces a populated `TARGETLIB`, header members in `H.FILE`, documentation in `DOCS.FILE`, an installed `ZLIB.INC` member, compiled modules, a service program named by `SRVPGM`, and both static and dynamic binding directories. Rebuilds are signaled by `LINK=YES` transitions and by object timestamps requiring recompilation.
