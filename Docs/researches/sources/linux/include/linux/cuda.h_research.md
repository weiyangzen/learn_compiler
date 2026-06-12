# Research: sources/linux/include/linux/cuda.h

## Purpose
This header declares interfaces for the VIA CUDA controller used on older Apple systems for ADB, RTC, and polling support.

## Important APIs/data structures
APIs include `find_via_cuda()`, `cuda_request()`, `cuda_poll()`, `cuda_get_time()`, and `cuda_set_rtc_time()`. It references `struct adb_request` and `struct rtc_time`.

## Control flow
Platform setup probes for the CUDA controller, clients submit ADB/controller requests through `cuda_request()`, polling services pending controller work, and RTC helpers get or set time through the CUDA device.

## Dependencies
It depends on ADB bus definitions and RTC time structures from included kernel headers or includers.

## Integration points
The header integrates PowerMac/Apple platform code, ADB input/device handling, CUDA interrupt or polling paths, and RTC timekeeping.

## Risks
This is legacy platform hardware; callers must handle absence of CUDA and request failures. Polling and request submission must coordinate with controller state to avoid lost ADB/RTC transactions.

## Test/build signals
Build coverage comes from Apple/PowerMac CUDA configurations. Runtime signals include successful controller discovery, ADB request completion, polling progress, and RTC read/set behavior on supported hardware.
