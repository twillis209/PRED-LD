# Building PRED-LD as a Conda Package

This directory contains the recipe for building PRED-LD as a conda package using rattler-build.

## Building the Package

```bash
cd /home/tomw/computing_repos/PRED-LD
rattler-build build --recipe conda-recipe
```

The built package will be in `output/noarch/pred-ld-1.0.0-*.tar.bz2`

## Uploading to anaconda.org

### To your personal channel:
```bash
rattler-build upload anaconda -o twillis209 output/noarch/pred-ld-1.0.0-pyh4616a5c_0.conda
```

## After Upload

Users can install with:
```bash
# From your channel
conda install -c YOUR_USERNAME pred-ld

# Or add to environment.yaml
channels:
  - YOUR_USERNAME
  - conda-forge
dependencies:
  - pred-ld
```

## Updating the Package

To release a new version:
1. Update version in `setup.py`
2. Update version and rev (git commit hash) in `conda-recipe/recipe.yaml`
3. Rebuild and upload
