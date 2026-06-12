# Research: sources/linux/tools/testing/selftests/media_tests/media_dev_allocator.sh

## Purpose
This script manually tests media device allocator behavior when related media and audio USB drivers are unbound and rebound in different orders. It checks whether `/dev/media*` presence follows expected lifetime rules.

## Important APIs/Data Structures
It accepts two driver names, forms `/sys/bus/usb/drivers/$1` and `$2`, discovers device IDs with `ls -d *-*` and `*-*.1`, writes those IDs to `unbind` and `bind`, and lists `/dev/media*` after each transition.

## Control Flow
The script prints driver/device context, unbinds the media side and expects the media node to remain, unbinds the audio side and expects deletion, then binds both back and performs an interleaved unbind/bind sequence with sleeps between transitions.

## Dependencies
It requires root permissions, USB media/audio drivers with sysfs bind/unbind support, correct driver arguments, `/dev/media*`, and shell utilities such as `ls` and `cd`.

## Integration Points
It supports regression testing of shared media device allocation across multiple drivers, complementing ioctl-loop binaries that hold media fds open during device removal.

## Risks
The script assumes a single matching sysfs device per driver pattern and may pick unintended devices. It does not fail on unexpected `ls /dev/media*` output; interpretation is manual. Unbinding real devices can disrupt active workloads.

## Test/Build Signals
No compile step exists. Runtime output labels each phase and lists device nodes; pass/fail is determined by expected node persistence/deletion and absence of kernel warnings or use-after-free reports.
