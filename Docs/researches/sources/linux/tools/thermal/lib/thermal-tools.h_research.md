# Research: sources/linux/tools/thermal/lib/thermal-tools.h

## Purpose
This umbrella header exposes the thermal-tools support library interfaces in one include. It bundles logging, mainloop, and uptime/time conversion helpers.

## Important APIs/Data Structures
It includes `log.h`, `mainloop.h`, and `uptimeofday.h`, thereby exporting the logging macros/functions, epoll mainloop API, and uptime-of-day conversion functions.

## Control Flow
There is no runtime control flow. Include-time behavior is limited to making the three component headers available under one guard.

## Dependencies
It depends on the three local library headers and their implementations at link time.

## Integration Points
Thermal-engine and thermometer include this file rather than individual support headers. It is the stable local facade for tools under `tools/thermal`.

## Risks
Adding broad includes here increases coupling and can introduce macro/name collisions into all thermal tools. The header guard name is short enough to risk collision with other project-local headers.

## Test/Build Signals
Build success of all thermal tools confirms the umbrella include continues to expose required APIs. There is no standalone runtime signal.
