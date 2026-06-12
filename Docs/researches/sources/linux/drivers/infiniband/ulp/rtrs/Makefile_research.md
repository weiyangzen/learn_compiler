# Research: sources/linux/drivers/infiniband/ulp/rtrs/Makefile

## Purpose

`rtrs/Makefile` defines the Kbuild composition of RTRS core, client, and server modules. It groups multiple source files into module objects and sets include flags needed for tracepoint compilation.

## Important APIs/Data Structures

- `rtrs-client-y` includes `rtrs-clt.o`, `rtrs-clt-stats.o`, `rtrs-clt-sysfs.o`, and `rtrs-clt-trace.o`.
- `rtrs-server-y` includes `rtrs-srv.o`, `rtrs-srv-stats.o`, `rtrs-srv-sysfs.o`, and `rtrs-srv-trace.o`.
- `rtrs-core-y` includes `rtrs.o`.
- Object mappings bind `CONFIG_INFINIBAND_RTRS`, `CONFIG_INFINIBAND_RTRS_CLIENT`, and `CONFIG_INFINIBAND_RTRS_SERVER` to their composite objects.
- `CFLAGS_rtrs-clt-trace.o = -I$(src)` and the server equivalent support local trace header inclusion.

## Control Flow

There is no runtime control flow. Kbuild expands composite object lists based on the Kconfig symbols. Trace object-specific CFLAGS ensure `TRACE_INCLUDE_PATH .` can resolve local trace headers during tracepoint generation.

## Dependencies

The file depends on symbols from `rtrs/Kconfig` and all listed source files existing in the directory. The trace CFLAGS depend on local include path behavior expected by Linux tracepoint headers.

## Integration Points

- Integrates RTRS core, client, and server source groups into RDMA ULP builds.
- Includes the client support files in this work item in the `rtrs-client` module.
- Connects `rtrs-clt-trace.c` and `rtrs-clt-trace.h` with Kbuild trace generation.

## Risks

- Missing trace include flags can break builds because trace headers use local `TRACE_INCLUDE_FILE`/`TRACE_INCLUDE_PATH`.
- Composite object lists must stay synchronized with source file additions or functions may be missing at link time.
- Client and server trace CFLAGS are object-specific, so renaming trace files requires Makefile updates.

## Test/Build Signals

- `CONFIG_INFINIBAND_RTRS_CLIENT=m` should compile and link all `rtrs-client-y` objects into the client module.
- Tracepoint build should generate definitions from `rtrs-clt-trace.c` without include-path failures.
- Enabling client/server independently should include only the matching composite object plus core selected by Kconfig.
