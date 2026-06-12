# Research: sources/linux/tools/testing/selftests/devices/probe/Makefile

## Purpose
Registers the discoverable-device probe test and stages board YAML definitions.

## Important APIs/Data Structures
Declares TEST_PROGS := test_discoverable_devices.py, TEST_FILES := boards, and includes ../../lib.mk.

## Control Flow
lib.mk runs the Python test and makes the boards directory available in the test environment.

## Dependencies
Depends on Python 3, PyYAML, ksft.py, sysfs, and board YAML files.

## Integration Points
Connects platform-specific USB/PCI presence checks to the devices/probe selftest suite.

## Risks
If boards is not staged, the test exits fail rather than skip. Board coverage is platform-specific.

## Test/Build Signals
Successful setup lets the Python test locate a matching YAML file under boards.
