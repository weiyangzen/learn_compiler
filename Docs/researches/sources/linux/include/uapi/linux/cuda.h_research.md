# Research: sources/linux/include/uapi/linux/cuda.h

## Purpose
This header publishes command byte constants for communicating with the CUDA microcontroller used for ADB, system power, RTC, PRAM, and related platform functions.

## Important APIs/Data Structures
There are no structs. The ABI is a set of CUDA second-byte command constants such as `CUDA_WARM_START`, `CUDA_AUTOPOLL`, `CUDA_GET_TIME`, `CUDA_SET_TIME`, `CUDA_POWERDOWN`, `CUDA_RESET_SYSTEM`, `CUDA_SET_AUTO_RATE`, `CUDA_GET_DEVICE_LIST`, and `CUDA_GET_SET_IIC`.

## Control Flow
Higher-level CUDA drivers or tools construct controller messages and place one of these command values in the command byte. The microcontroller executes the requested platform operation or returns associated data.

## Dependencies
The file is standalone.

## Integration Points
It integrates legacy PowerPC/Apple CUDA controller code, ADB handling, RTC/PRAM operations, and system power management.

## Risks
Commands perform low-level platform operations, including reset and powerdown. Misusing numeric command values can affect system power state or controller configuration.

## Test/Build Signals
Build signals are platform code compiling with the command constants. Runtime signals include successful time/PRAM/device-list requests and controlled behavior for reset or power commands on supported CUDA hardware.
