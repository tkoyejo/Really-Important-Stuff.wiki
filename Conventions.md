## In-file commenting

    #########################
    ## Ping Pong Shiny App ##
    #########################

    ####  Top-level collapsible header  ####
    #this is where you clear the environment, or load packages
    
    ## Subheader about a section of code within the top-level section
    #Describing the code directly below me. You can offset arguments within functions with line breaks...
    select(df,
           var1, var2) #You can comment out here too
    
    #And keep a clear line between different functions
    sum(df)
    
    #Larger loops, if statements, and functions with other functions/code within them should be offset
    function(x) {
      
      print(sum(x))
    
    }
    
    ####  Header 2  ####


## Order of Files:

Data prep (load previous df(s), save df(s) at end)
  
  - Scraping.R
  - Data Cleaning.R
  - Data Manipulation.R
  - Create dfPoint.R
  - dfPoint QC.R
  - Update dfMatch.R

Plot prep (load finalized df, don't save at end)
  
  - WinPlot Data Prep.R
  - ScorePlot Data Prep.R
  - DIPlot Data Prep.R