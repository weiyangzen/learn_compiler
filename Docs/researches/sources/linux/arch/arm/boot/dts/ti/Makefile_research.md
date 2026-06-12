# Research: sources/linux/arch/arm/boot/dts/ti/Makefile

## Purpose
This top-level TI DTS makefile delegates DTB target definitions to vendor subdirectories. It is a routing layer rather than a board manifest itself.

## Important APIs/Data Structures
Its interface is the Kbuild `subdir-y += ...` mechanism, listing `davinci`, `keystone`, and `omap`. The subdirectory list is the key data structure.

## Control Flow
During the ARM DTS build, Kbuild descends into each listed TI subdirectory and evaluates the DTB rules there. The actual board target enumeration is deferred to those child makefiles.

## Dependencies
It depends on the presence of the three subdirectories and on their internal makefiles exposing valid DTB lists. It also relies on the parent ARM DTS build system honoring `subdir-y`.

## Integration Points
This file integrates TI’s large board portfolio into the generic ARM DTS build in a structured way. It is the parent node connecting DaVinci, Keystone, and OMAP device-tree manifests.

## Risks
The main risk is omission: adding a new TI family subtree requires updating this delegating makefile or the entire subtree stays invisible to `dtbs`. Beyond that, control is intentionally thin.

## Test/Build Signals
The build signal is that the child makefiles are reached and their DTBs compile. Any failure to recurse into a TI family is usually immediately visible as missing output.
