# Research: sources/linux/include/linux/firmware-map.h

## Purpose
This header declares helpers for recording firmware-provided physical memory regions in the kernel firmware map.

## Important APIs/Data Structures
The APIs are `firmware_map_add_early`, `firmware_map_add_hotplug`, and `firmware_map_remove`, each describing address ranges and firmware map type strings.

## Control Flow
Early boot code adds firmware map entries before full device initialization, memory hotplug code can add entries later, and removal paths delete ranges when memory is unplugged or no longer represented.

## Dependencies
It includes `linux/list.h`, implying entries are maintained in list-backed firmware map state elsewhere.

## Integration Points
Architecture boot memory discovery, sysfs firmware memory map exposure, and memory hotplug code integrate through these declarations.

## Risks
Incorrect start/end ranges can misrepresent reserved or hotplug memory to userspace. Early additions must be safe before normal allocators are fully available.

## Test/Build Signals
Build signals are architecture firmware-map and memory-hotplug code. Runtime signals include firmware memory map sysfs contents and hotplug add/remove tests.
