# Research: sources/linux/io_uring/epoll.h

## Purpose
`epoll.h` declares io_uring epoll operation handlers when epoll support is configured.

## Important APIs/Data Structures
Under `CONFIG_EPOLL`, it declares prep and issue functions for epoll ctl and wait operations. No stubs are provided for disabled builds.

## Control Flow
There is no executable flow in enabled builds. Disabled builds expose no declarations from this header.

## Dependencies
It relies on including code having `struct io_kiocb` and `struct io_uring_sqe` visible and on `CONFIG_EPOLL` controlling object inclusion.

## Integration Points
Opcode definition code includes this header for epoll handlers, while `epoll.c` implements them.

## Risks
The lack of disabled stubs means callers must guard references consistently with `CONFIG_EPOLL`.

## Test/Build Signals
Config builds with `CONFIG_EPOLL=y` and disabled validate correct conditional references.
