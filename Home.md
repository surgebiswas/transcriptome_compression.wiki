##Paper outline##

### General To Do: ###
- Check to see if samples in the south of the mouse PCA are embyronic (e.g. embryonic liver). 
- Context specific compressions (e.g. brain tissue).
- Modify marker OMP to include ridge regression after every iteration. This way markers are selected with out of sample performance in mind.
- Run prospective performance evaluation code up to 500 markers.
- Standardize quality filtering procedures between A. thaliana and M. musculus and come up with justifications for each step.
- Bring mouse download up to date. 
- Bring thaliana download up to date.

###Figure 1###

The eukaryotic transcriptome is compressible:
- Exponential growth of publicly available data (DONE)
- Our publically available data as a representation of the true transcriptome. PCA splits by tissue/development.
- Percent variance explained vs. number of components. Original and permuted data. (DONE)

To do for thesis:
- Finish annotating M. musculus PCA metadata on preliminary download (of ~11K transcriptomes) (July 15)
- Filter outliers in M. musculus PCA -- these seem to be mostly low input RNA or single cell samples (DONE).
- Consider re-classing "spleen" to hematopoetic
- Consider splitting hematopoietic class into myeloid and lymphoid.
- Rename central nervous system to just nervous system

To additionally do for paper:
- Finish complete mouse download (July 21).

Notes:
- It seems that the epithelial tissue samples in the embryonic/stem cell/reproductive cluster are cancers. Bring this up in the text? Mark all tumor samples and see if they tend to be more stem-cell like.


###Figure 2###
A small number of transcripts are required to accurately reconstruct and prospectively predict the eukaryotic transcriptome:
- Heatmaps of variable genes showing original data and reconstructed data, with markers marked.
- Reconstruction percent variance explained as a function of number of genes entered.
- Density map of all genes, illustrating prospective performance in test set.
- Prospective performance improvement with increasing number of samples.
- Connectedness of markers to the rest of the transcriptome.

To do for thesis:
- Make heat map of all data for A. thaliana, original and reconstructed approximation with markers marked (DONE)
- Make heatmaps of all data for M. musculus, original and reconstructed approximation with markers marked (July 17)
- Perc. var. explained vs. number of genes for A. thaliana and M. musculus (July 17).
- Determine training and test sets for M. musculus, and run decomposition on training set. (start ASAP, finish by July 20).
- Density maps of prospective performance for A. thaliana and M. musculus (July 22).

To additionally do for paper:
- Prospective performance improvement with increasing number of samples.
- Connectedness of markers to the rest of the transcriptome. Functional enrichments for poorly connected genes.
- Biology of these genes? Connectivity?

###Figure 3###
The compressibility of the eukaryotic transcriptome can be leveraged for performing high-throughput screens.
- Plot of hypocotyl growth rates, temp response index from markers, TRI from full transcriptome, heat map of full transcriptome with markers.

To do for thesis: 
- Plot of hypocotyl growth rates, temp response index from markers, TRI from full transcriptome, heat map of full transcriptome with markers (do if there is time).

July 23 - Aug 3 write.
Submit Aug 4.


Discussion points:
- Properties of hard to predict genes?
- Improving the decomposition method.
- Leveraging information from related organisms.
- Biology of selected markers.
- Mixture of tradict models linearly weighted by marker level distance to each.
 